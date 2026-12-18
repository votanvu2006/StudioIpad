# Studio trên iPad

Giao diện cảm ứng để bật máy bàn Ubuntu, cấp điện cho bộ sạc Legion và điều khiển đèn màn hình Yeelight. Home Assistant chạy trên một thiết bị luôn bật và phục vụ dashboard cho Safari trong mạng nhà.

## Cài đặt

1. Trong Home Assistant, thêm tích hợp **Wake on LAN**. Bạn có thể thử máy bàn ngay ở giai đoạn này.
2. Sao chép `dashboard.yaml` và `studio-package.yaml` vào thư mục chứa `configuration.yaml`. Thêm hai khóa trong `secrets.example.yaml` vào `secrets.yaml`, rồi thay bằng MAC và địa chỉ broadcast thực tế. Giữ các giá trị này trong cấu hình cài đặt của bạn.
3. Gộp cấu hình dưới đây vào `configuration.yaml`. Nếu đã có `homeassistant:`, `lovelace:` hoặc các mục con tương ứng thì thêm vào cấu trúc đang có.

```yaml
homeassistant:
  packages:
    studio: !include studio-package.yaml

lovelace:
  dashboards:
    studio-panel:
      mode: yaml
      title: Studio
      icon: mdi:desk
      show_in_sidebar: true
      filename: dashboard.yaml
```

4. Kiểm tra cấu hình và khởi động lại Home Assistant. Mở **Studio** từ thanh bên trên iPad. Có thể dùng **Share → Add to Home Screen** trong Safari để mở nhanh.

## Thêm laptop và đèn

Thêm ổ cắm thông minh và Yeelight khi các thiết bị sẵn sàng. Gán entity ID là `switch.studio_laptop_charger` cho ổ cắm và `light.studio_yeelight` cho đèn. Tích hợp Yeelight trực tiếp cần mẫu tương thích có LAN Control. Dashboard hiện nút của từng thiết bị khi Home Assistant nhận được trạng thái bật hoặc tắt. Nút **Bật Studio** hiện khi cả hai đều sẵn sàng.

## Lưu Wake-on-LAN trên Ubuntu

Nếu cổng Ethernet hỗ trợ chế độ `g` nhưng báo `Wake-on: d` sau khi khởi động, lưu chế độ magic packet trong cấu hình NetworkManager. Thay `enp1s0` bằng tên cổng Ethernet của máy nếu cần.

```bash
profile="$(nmcli -g GENERAL.CONNECTION device show enp1s0)"
sudo nmcli connection modify "$profile" 802-3-ethernet.wake-on-lan magic
sudo ethtool -s enp1s0 wol g
sudo ethtool enp1s0 | grep -i 'wake-on'
```

Sau khi bật lại từ Shutdown, chạy lại lệnh kiểm tra. Kết quả `Wake-on: g` xác nhận cấu hình đã được áp dụng ở lần khởi động đó.

Trên iPad Gen 7, nút **Bật máy bàn** đã được thử thành công với MSI B460M-A PRO chạy Ubuntu từ cả Suspend và Shutdown.

## Thử thiết bị

- **Máy bàn**. Xác nhận Ubuntu báo `Wake-on: g` trên cổng LAN. Bấm **Bật máy bàn** khi máy đang Suspend rồi thử lại từ Shutdown. Lệnh gửi gói WoL không đo máy đã khởi động hay chưa.
- **Legion**. Kiểm tra laptop tự khởi động khi cấp lại điện cho bộ sạc. Sau khi Shutdown laptop, đưa ổ sạc về trạng thái tắt để chuẩn bị lần bật tiếp theo. Nút **Bật laptop** chỉ cấp điện cho ổ đang tắt.
- **Đèn**. Thử bật/tắt từng lần bằng ô **Đèn màn hình**. Nút **Bật Studio** gửi ba lệnh song song và đặt đèn sang trạng thái bật.

## Tài liệu

- [Dashboard YAML](https://www.home-assistant.io/dashboards/dashboards/)
- [Configuration packages](https://www.home-assistant.io/docs/configuration/packages/)
- [Wake on LAN](https://www.home-assistant.io/integrations/wake_on_lan/)
- [Yeelight](https://www.home-assistant.io/integrations/yeelight/)
