Chúng tôi sủ dụng BunnyCDN làm máy chủ lưu trữ. Lý do: [Review](https://www.techradar.com/reviews/bunny-cdn)
Để thiết lập vui lòng thêm các dòng sau vào environment

```
BUNNY_STORAGE_NAME=
BUNNY_STORAGE_SERVER=
BUNNY_ACCESS_KEY=
CDN_DOMAIN=
```
- Để bảo mật tài nguyên vui lòng đặt ```SECURE_ENABLE = 1```
- Xem thêm: [How to sign URLs](https://support.bunny.net/hc/en-us/articles/360016055099-How-to-sign-URLs-for-BunnyCDN-Token-Authentication)