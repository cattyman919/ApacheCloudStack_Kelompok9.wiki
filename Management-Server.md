# Management Server Setup

## Video Guideline

[![Apache Cloudstack Installation](https://img.youtube.com/vi/VlF2fn_pIzA/0.jpg)](https://youtu.be/VlF2fn_pIzA)

## Tambahkan repository:

```bash
echo 'deb https://download.cloudstack.org/ubuntu focal 4.20' | sudo tee /etc/apt/sources.list.d/cloudstack.list
wget -O - https://download.cloudstack.org/release.asc | sudo tee /etc/apt/trusted.gpg.d/cloudstack.asc
sudo apt update
```

## Instalasi CloudStack:

```bash
sudo apt install cloudstack-management
```