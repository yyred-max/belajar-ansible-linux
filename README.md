# 🤖 Belajar Ansible: Otomatisasi Konfigurasi Server Linux

Repository ini berisi praktik dasar *Infrastructure as Code* / *Configuration Management* menggunakan **Ansible** untuk mengotomatiskan instalasi paket dan konfigurasi direktori di sistem operasi Linux.

## 📂 Struktur Proyek
* `inventory.ini` : Daftar target server yang dikelola oleh Ansible.
* `playbook.yml` : Resep otomatisasi YAML untuk instalasi paket (`curl`, `tree`) dan pembuatan direktori/file sistem.

## 🚀 Cara Menjalankan
```bash
ansible-playbook -i inventory.ini playbook.yml
```
