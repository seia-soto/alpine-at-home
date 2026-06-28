# Alpine at home

This describes how do I setup the server at home. It's highly opinioned and
personalised, which means it may not suitable for everyone.

At the moment, this set of documents provides you a how-to-setup manual but also
gives you better understanding allowing better troubleshooting.

---

# Host machine

Before starting, here are the list of machines and configurations I've used.
This is useful when you try to look at the performance impact of the setup.

Intel i7-8550U with 24GB LPDDR4 RAM
- Debian: LVM and Incus (previously LXC); incl. Docker in Incus
- Alpine: LVM and Incus (previously LXC); incl. Docker in Incus
- Alpine: LVM and Docker

Intel i5-14600K with 64GB DDR4 RAM and 4 of 24TB disks
- Alpine diskless mode: ZFS and rootless Podman

## Alpine Linux

I use Alpine Linux for nearly everything, especially for host machine operating
system. I love its simplicity everywhere along with OpenRC for service
management. Not every self-hostable application but almost all applications I
rely on comes with Docker image plays a role as well.

I don't need something complicated on my host machine that would lead to system
reinstallation. You can just recreate a volume using cloud providers but it's
not a case for bare-metals unless you setup some special systems such as
diskless, snapshotting, or initramfs systems.

Given those advantages, just topping Podman, Docker, or Incus (previously LXC
developed by Incus but acquired by Canonical later) would be enough for your
system. Making things situated by container recreation makes work so much easier
. There's no need to check your machine again in most cases.

At this point, might say Debian could be a great alternative. That's true but I
feel everything is better aligned with OpenRC and Alpine's package manager. I
wouldn't mind choosing Debian over Alpine. However, it's also important to know
that I assume you use containers and it wouldn't experience potential issues
from busybox and musl libc while using applications.

### Image variations

- https://alpinelinux.org/downloads/

There are multiple available images on Alpine Linux website. For host machine,
starting with "standard" or "extended" is preferred. "Extended" image contains
more tools to diagnose and fix the issues coming from the initial setup process.
Nothing wrong with "standard" image but "extended" may help a lot and still not
heavy.

Sometimes, I need a set of tools to deal with setting up "diskless system" and
"extended" image coming with various toolkits makes my life easier. You can try
to take the cost of "extended" image to tackle the operational difficulties.

### Diskless mode

- https://wiki.alpinelinux.org/wiki/Diskless_Mode

Having diskless system is great as it can revert all the changes you've made in
specific snapshot. I thought that this could be a great alternative than having
a layer of Incus container. Just to prevent further host reinstallation.

I don't have a strong opinion on this yet. However, I felt very much of
convenience when setting up the whole system. Since Linux doesn't have a "system
reset", just rebooting the system and having previous version made my life
comfier. Also, it was so nice that every package I installed to tackle the
problem will be cleaned up in next boot.

**Remounting system directory in rw mode**

When modifying system kernel, you need to remount the directory including boot
resources. You can issue `mount -o remount,rw /media/<dev>` to make it writable.

**Upgrading to next Alpine Linux release**

- https://wiki.alpinelinux.org/wiki/Diskless_Mode#Upgrading_a_diskless_system
- https://wiki.alpinelinux.org/wiki/Upgrading_Alpine_Linux_to_a_new_release_branch#Upgrading_diskless_and_data_disk_mode_installs_to_latest_release
- https://wiki.alpinelinux.org/wiki/Upgrading_Alpine_Linux_to_a_new_release_branch#Upgrading_Alpine_Linux_on_other_removable_media_(such_as_CF/USB)

First of all, modify `/etc/apk/repositories` to the latest version and run
package upgrades.

```sh
# Modify version strings
vi /etc/apk/repositories
apk update
apk upgrade --update-cache --available
# Commit changes to overlayfs
lbu ci
```

Unlike package upgrades, this changes are not revertable per Alpine Linux
documentation. However, it's still possible to load the whole system from the
dedicated installation media such as Alpine Image in portable media. It will
automatically find and load the overlay file (`.apkovl`). If you made any
changes to the system, make sure you have a whole backup of that partition or
have deltas from the original.

Still, this is applicable to the systems with broken kernel coming from
accidental misuse of the `update-kernel` command. If you're not sure what to do,
create the latest installation media and try to boot from it. Then follow the
below steps.

Download the latest Alpine Linux image. You can find it from downloads section
of the website, or fill the following placeholders. You can use the following
template if you're using Alpine Linux 2.2.3 or newer per documentation.

```
https://dl-cdn.alpinelinux.org/alpine/<branch>/releases/<arch>/alpine-<variant>-<version>-<arch>.iso
```

Ensure the `/media/<vol>/boot` is writable and run `setup-bootable` command to
setup the boot sequence.

> **Warning**
>
> Depending on the system structure, your path to the device may vary. Please,
> reference the official documentation before continuing and double check the
> resulting path.

> **Warning**
>
> Always note that your file system may experience conflict in this process. For
> an instance, your existing disk volume and new file system kernel driver
> cannot work together, you should prepare for the rollback.

```sh
wget "<url>"
setup-bootable -u "alpine-extended-<version>-<arch>.iso" "/media/<vol>"
lbu ci
sync && reboot
```

### Packages

- https://pkgs.alpinelinux.org/contents

Using complicated tools like Incus could lead you to missing binaries in
runtime. You can use the above website to quickly search the package name that
contains your binary or use `apk search` feature. Also, you can find setup
documentation on the official Alpine Linux wiki in case of many packages.
Especially the official Alpine Linux wiki is helpful if you're moving from other
distros.

### Etcetera

- https://wiki.alpinelinux.org/wiki/CPU_Microcode
- https://wiki.alpinelinux.org/wiki/Intel_Video

**sysctl.d**

```sh
# cat /etc/sysctl.d/10-system.conf 
kernel.panic = 10

# cat /etc/sysctl.d/50-network-stack.conf 
net.ipv4.ip_forward = 1

# cat /etc/sysctl.d/60-network-security.conf 
net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.default.rp_filter=1

# cat /etc/sysctl.d/99-tailscale.conf 
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

## Podman

- https://wiki.alpinelinux.org/wiki/Podman

I completely moved the runtime from Docker to Podman on Linux, still keeping the
docker compose definitions. The intention behind in this action is to play with
rootless and daemonless environment. Also, I felt that having multiple layers of
containers in the deployment environment makes the problem solving complicated.
I ended up using OpenRC init scripts with rootless podman. It's powerful enough
and I feel way less stress managing them as I have better understanding on how
they work.

### Rootless and daemonless environment

Despite all the advantanges, you need to understand side-effects from using
Podman as daemonless container manager. It doesn't perform health-checking
automatically. If your compose file contains health-check constraints,
`podman-compose` would not continue deploying containers under constraints.
If you perform health-check, `podman-compose` will recognise the new state and
continue the task. However, it won't happen unless the health-check is actually
performed by any chance.

Also, some cgroup constraints may not work in rootless environment. The
workaround exists but it might make your setup too complicated depending on the
requirement. For an example, you might need to setup another user just to grant
permission to the specific resource such as GPU. It could be a lot more than
just sharing the compose file, and make you puzzled in future problem solving.

**Ensuring configurations are saved in overlayfs**

If you're using Alpine Linux diskless mode, please make sure that your changes
are included in the protected paths.

```sh
chown -R "<user>:<user>" "/home/<user>"
# Keep the home directory for proper permission
lbu add "/home/<user>"
# Nuke everything after reboot
lbu ex "/home/<user>/*"
# Save configurations
lbu ci
```

**Sharing a graphic resource**

This assumes you to have a Intel Video driver installed, note that it could be
different per your driver details. In most of cases, you can add user to `video`
group to grant access to the resource.

```sh
adduser "<user>" video
```

Then add annotation to the involved container: `run.oci.keep_original_groups=1`.
It will look like the below in the compose file.

```yml
services:
  service:
    ...
    annotations:
      run.oci.keep_original_groups: '1'
```

The thing is that you won't be able to use `device_cgroup_rules` which cannot be
done from the userspace for your resource. You will need to remove the whole
restriction instead.

**Integrating with OpenRC**

Create a new group and user pair: `addgroup -S pod` and
`adduser -S -D -h /var/lib/pod -s /sbin/nologin -G pod pod` (replace `pod`).

Then place the service file under `/etc/init.d/`.

```sh
#!/sbin/openrc-run

user="pod"
group="pod"
directory="/var/lib/${RC_SVCNAME}"

depend() {
  # note: append zfs-mount if it depends on zfs dataset
  need net
  after firewall
}

start_pre() {
  checkpath -d -m 755 -o "pod:pod" /var/lib/pod

  checkpath -f -m 644 -o "pod:pod" /var/lib/pod/docker-compose.yaml
}

start() {
  cd "${directory}"
  su -s /bin/sh "${user}" -c '/usr/bin/podman compose up -d --remove-orphans'
}

stop() {
  cd "${directory}"
  su -s /bin/sh "${user}" -c '/usr/bin/podman compose down --remove-orphans'
}

status() {
  cd "${directory}"
  su -s /bin/sh "${user}" -c '/usr/bin/podman ps'
}

logs() {
  cd "${directory}"
  su -s /bin/sh "${user}" -c '/usr/bin/podman compose logs'
}

logsf() {
  cd "${directory}"
  su -s /bin/sh "${user}" -c '/usr/bin/podman compose logs -f'
}
```

## Ingress

Depending on the preference, there is two possible ways to setup the ingress.
Directly exposing service is generally not recommended as it might reveal more
attack surface and it's convenient to host virtual hosts through reverse proxy
setup. I use Caddy as I believe it gives me the simplest setup. However, you
still might want other options if you want to combine UDP proxying and more.

### Container

You cannot listen to the ports lower than 1024 on Linux unless you change the
configuration. Setting up the forwarding `iptables` rules is recommended.

In this case, you can create a network (e.g. `ingress`). Make sure you're
creating a network under proper user.

```sh
podman network create "<name>"
```

Then define it as an external network in the compose file with aliases to allow
other containers to access external dependencies through ingress. It should look
like the below.

```yml
services:
  ingress:
    networks:
      ingress:
        aliases:
          - domain.tld
    ports:
      - 80
      - 443
      - 443/udp

networks:
  ingress:
    external: true
```

You might want to create multiple networks in case you want to administrate
network activities per applications. For an instance, LDAP service could be
strictly separated rather than other services.

### Package manager

In most cases, install and configure the ingress using the package manager.

```sh
apk add caddy
```

Afterwards, you can let other services communicate through the ingress using
`extra_hosts` property. The `host-gateway` property is supported by both Docker
and Podman. Also, you shouldn't be exposing the port of services without the
hostname prefix: `127.0.0.1`. It will be available everywhere unless you setup
specific firewall rules.

```yml
services:
  service:
    ports:
      - '127.0.0.1:23010:80'
    extra_hosts:
      - another-service.domain.tld:host-gateway
```

The `expose` property will allow communication within the network and `ports`
property which stands for `publish` option in Docker CLI will let container to
be exposed across all available network unless the hostname is specified.

**With Tailscale**

Tailscale's MagicDNS can provide you an automatic DNS to the ingress. You don't
need to setup something special but listen on host machine's address. Acquire
the host machine IP address in the Tailnet and configure the MagicDNS with
desired domain names.

It's still good to combine with `extra_hosts` as Tailnet could be unstable,
which is *mostly not* the case.
