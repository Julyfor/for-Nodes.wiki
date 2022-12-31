apt update
apt upgrade
apt install curl git -y
curl — proto ‘=https’ — tlsv1.2 -sSf https://sh.rustup.rs | sh 

source "$HOME/.cargo/env"
curl — proto ‘=https’ — tlsv1.2 -sSf https://fuellabs.github.io/fuelup/fuelup-init.sh | sh

export PATH="${HOME}/.fuelup/bin:${PATH}"
mkdir fuel-project
cd fuel-project
forc new counter-contract
