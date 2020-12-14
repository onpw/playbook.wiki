**SETUP CHO THIẾT BỊ VÀ KIỂM TRA TRÊN HỆ THỐNG**

1. **HOSTNAME CỦA THIẾT BỊ WIFI THEO ID (1000-9999)**

> uci set system.@system[0].hostname=client[ID]

> uci commit system

> echo $(uci get system.@system[0].hostname) > /proc/sys/kernel/hostname

2. **CÀI ĐẶT CÁC GÓI CẦN THIẾT**

> opkg install prometheus-node-exporter-lua sshtunnel libustream-openssl


3. **CẤU HÌNH CHO SSHTUNNEL**

- Cấu hình file: /etc/config/sshtunnel
```
config server proxy
        option user                     noaccess
        option hostname                 210.2.86.139
        option port                     10122
        option retrydelay               1
        option CheckHostIP              yes
        option ServerAliveCountMax      3
        option ServerAliveInterval      0
        option StrictHostKeyChecking    accept-new
        option TCPKeepAlive             yes

# Config for server ID 1000
config tunnelR ssh
        option server           proxy
        option remoteaddress    *
        option remoteport       [ID]1
        option localaddress     127.0.0.1
        option localport        22

config tunnelR node_exporter
        option server           proxy
        option remoteaddress    *
        option remoteport       [ID]2
        option localaddress     127.0.0.1
        option localport        9100
```

Restart lại để cập nhật cấu hình này

> service sshtunnel restart

4. **PHÂN QUYỀN CHO SYSADMIN VÀ CONTROLLER TRUY CẬP THIẾT BỊ**

**ĐỐI VỚI THIẾT BỊ SỬ DỤNG DROPBEAR**

> vim /etc/dropbear/authorized_keys

**ĐỐI VỚI THIẾT BỊ SỬ DỤNG OPENSSH**

> mkdir ~/.ssh

> chmod 700 ~/.ssh

> touch ~/.ssh/authorized_keys

> chmod 600 ~/.ssh/authorized_keys

> vim ~/.ssh/authorized_keys

```
# sysadmin list public key
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDGEcehTSIl9G3DUz6f/78HIBLqv94Pi2gLNKkSRKrAW2OQGA47QuboPsohLu9R8NlqOuln4vP3rgSADtuEHuvzpDqpODXFUg/pU9RoQX3eblwQEbKGyY9G4CbIBP9pWKSw9R5BGi6vxyYUGj22bwcZkJvcUUfpKjQKWtWE8MHTZ2yeWn7bCC6N3ZY4LSE68qg23T9+c2ISunxMGiDeSao4yhf1gIk055myyAnRFyZ875KO+LJ8YMoTI7An2MKThabQ/1o7CvKgMv+U0synomVTs6NN0qm5EzCFxJpWbnco1jWQ7Ft+eDHnF7sBIJAiHOmGsDa1Povba8m9s31rPAaz whoqjr9w
# controller system public key
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDU/RyUSODcxGMxS0NWmBXoxSSDLZGLaM97PRliqZN7d17toFn1YFcG7FODL5HO8dU75gfUaX8kssaXaC0GmMhUSGYjndqL3QbcqJO23GiDf2hY7XUHElFXE3YsLAi78xxbks0YHqIxNrVw2JTZikSeMysXlWDJn7TYnqwYz4PeMKm8oEXe1VblJx8WyxpKPd5+QD8RcVNEZKSOFL3UOsNEVIsdoI1Wai/Pi4exFM0oBAAkSruy9KUGqV7H0CBDD+3HwQBYJ54sPnoJBlYNcnJX8EpFsjlr5c+Ywpm5SM2dqvdognDLWTAk7ojcZrXY9IN7aqdeRT3PES/vYwfyp/v1fwXignznX68Nhm9B0+eHxQ7Uk0C449Mrfzw2UmsNB8vGfqjXjap8Beqgsu8kdcvmDG3r8Xa1xOCpoTKMbIr9Nxq242mVjMV19EbKafFAU6GSeFNt7rZDA4iWPYJhax90IkKIBwnwIkCECE8UFcTZMqVl8FY/P0hPK0r1zt3BIwc= monitor
```

[id_rsa.pub](uploads/213a2e1f22ab6d01330e44f1d8312b2b/id_rsa.pub)

5. **PHÂN QUYỀN CHO THIẾT BỊ TRUY CẬP MÁY CHỦ**

> wget https://gitlab.safedata.vn/root/documentation/-/wikis/uploads/c2b2ae50e2fef88e338d824329155bb5/id_dropbear -P /root/.ssh/ --no-check-certificate

> wget https://gitlab.safedata.vn/root/documentation/-/wikis/uploads/f41666d2ca05907deb65ef8c2559634f/id_rsa -P /root/.ssh/ --no-check-certificate

> chmod 600 /root/.ssh/id_*

6. **AUTO START KHI REBOOT THIẾT BỊ**
> service prometheus-node-exporter-lua enable

> service prometheus-node-exporter-lua restart

> service sshtunnel enable

> service sshtunnel restart


7. **KIỂM TRA CÁC VẤN ĐỀ**

* **prometheus-node-exporter-lua có chạy trên thiết bị wifi hay không?**

> netstat -nltp

![image1](uploads/a4eb5309f250e3b06868dfa8ea8a4791/image1.png)


*Thấy port 9100 đang chạy là OK. Reboot lại xem nó có tự động bật không.* 
*Nếu nó không tự động bật thì kiểm tra lại bước (3).*

* **prometheus-node-exporter-lua có chạy trên máy chủ grafana (proxy server cũng là nó) hay không?**

> netstat -nltp

![image2](uploads/d32e88c4f32b60316f600e77f18c9ebf/image2.png)

Thấy port [id]1 nghĩa là SSH đã hoạt động chính xác
Thấy port [id]2 nghĩa là Node Exporter đã hoạt động chính xác

*Reboot lại xem nó có tự động bật 2 port này không. Nếu nó không tự động bật thì kiểm tra lại bước (4)*
*Không có chuyện gì phải làm trên máy chủ grafana*
*Kiểm tra lại bước 5