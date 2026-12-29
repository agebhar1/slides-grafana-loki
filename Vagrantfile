# -*- mode: ruby -*-
# vi: set ft=ruby :

# sudo apt install -y libvirt-daemon virtiofsd
# sudo systemctl enable libvirtd
# sudo systemctl start libvirtd
# sudo usermod -aG libvirt $(whoami)
# sudo usermod -aG kvm $(whoami)

Vagrant.has_plugin?("vagrant-libvirt") || (
    puts "The 'vagrant-libvirt' plugin is required. Please install it with:"
    puts "$ vagrant plugin install vagrant-libvirt"
    false
)

Vagrant.configure("2") do |config|

    config.vm.box = 'Leap 16.1 (x86_64)'
    config.vm.box_url = 'https://download.opensuse.org/distribution/leap/16.1/appliances/Leap-16.1-Minimal-VM.x86_64-Vagrant.box'
    config.vm.box_download_checksum = 'https://download.opensuse.org/distribution/leap/16.1/appliances/Leap-16.1-Minimal-VM.x86_64-Vagrant.box.sha256'
    config.vm.box_download_checksum_type = 'sha512'

    config.vm.hostname = 'loki'
    config.vm.network :private_network,
        ip: '192.168.56.10',
        auto_config: false, # https://github.com/hashicorp/vagrant/issues/13753 ifup/ifdown not found
        libvirt__dhcp_enabled: false

    config.vm.provider :libvirt do |libvirt|
        libvirt.memory = 1024 * 16
        libvirt.cpus = 4
        libvirt.memorybacking :access, :mode => "shared"
    end

    config.vm.synced_folder "./", "/vagrant", type: "virtiofs"

    if Vagrant.has_plugin?("vagrant-proxyconf")
        # if required then configure the proxy
        config.proxy.enabled = false
    end

    config.vm.provision "shell", inline: $provision_private_network
    config.vm.provision "shell", inline: $provision_privileged
    config.vm.provision "shell", inline: $provision, privileged: false

end

$provision_private_network = <<-SCRIPT
nmcli connection modify 'Wired connection 2' \
  ipv4.method manual \
  ipv4.addresses 192.168.56.10/24 \
  ipv4.gateway 192.168.56.1
nmcli connection down 'Wired connection 2'
nmcli connection up 'Wired connection 2'
SCRIPT

$provision_privileged = <<-SCRIPT
zypper refresh
zypper --non-interactive update
zypper --non-interactive install docker docker-bash-completion htop jq tree tmux unzip
zypper --non-interactive install git-core go1.27 make

cat <<< $(jq '.["selinux-enabled"] = false' /etc/docker/daemon.json) > /etc/docker/daemon.json

systemctl enable docker
systemctl start docker
systemctl status docker

usermod -aG docker vagrant
SCRIPT

$provision = <<-SCRIPT
pushd /vagrant
test -e .env || ln -s dotenv .env || cp dotenv .env
popd

mkdir -p ~/{.docker/cli-plugins,loki,postgres,prometheus,otel/collector/storage/{compaction,exporters,receivers},rustfs}

#
# install Docker Compose
#
curl -L --silent https://github.com/docker/compose/releases/download/v5.8.1/docker-compose-linux-x86_64 -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose

#
# install Grafana logcli
#
curl -L --silent https://github.com/grafana/loki/releases/download/v2.9.17/logcli-linux-amd64.zip -o /tmp/logcli-linux-amd64.zip
unzip /tmp/logcli-linux-amd64.zip -d ~/.local/bin/
mv ~/.local/bin/logcli-linux-amd64 ~/.local/bin/logcli
chmod +x ~/.local/bin/logcli

#
# install Grafana xk6
#
GOBIN=~/.local/bin/ go install go.k6.io/xk6/cmd/xk6@v1.5.3

#
# build w/ loki k6 extension
#
mkdir -p src/github.com/grafana
pushd src/github.com/grafana
git clone https://github.com/grafana/xk6-loki
cd xk6-loki
git checkout v1.0.3
make k6
mv k6 ~/.local/bin/k6
popd

#
# install NVM and Node.js
#
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash
export NVM_DIR="$HOME/.config/nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install v24.24.0

cat << 'EOF' >> ~/.bashrc

export LOKI_ADDR=http://localhost:3100
eval "$(logcli --completion-script-bash)"
EOF

#
# install RustFS client -- https://github.com/rustfs/cli
#
curl -L --silent https://github.com/rustfs/cli/releases/download/v0.1.40/rustfs-cli-linux-amd64-v0.1.40.tar.gz | tar --directory ~/.local/bin/ -xzf -

chmod +x ~/.local/bin/rc

cat << 'EOF' >> ~/.bashrc

source <(rc completions bash)
EOF

#
# setup Loki bucket
#
newgrp - docker <<EOF
docker compose -f /vagrant/compose.yml up --quiet-pull --no-color --detach rustfs
EOF

(
export $(grep ^RUSTFS_ /vagrant/.env | xargs)
while ! rc alias set local http://localhost:9000 ${RUSTFS_ACCESS_KEY:-rustfsadmin} ${RUSTFS_SECRET_KEY:-rustfsadmin}; do
    sleep 1
done
)

rc admin user add local loki lokis3cr3t
rc admin policy attach local readwrite --user loki
rc bucket create local/loki-data
rc bucket lifecycle rule add local/loki-data --expiry-days 30

newgrp - docker <<EOF
docker compose -f /vagrant/compose.yml down
EOF

SCRIPT
