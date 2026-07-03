

<img width="1189" height="810" alt="grafik" src="https://github.com/user-attachments/assets/358acd77-fac2-4f7a-b8a6-f9585007db71" />

<img width="1189" height="810" alt="grafik" src="https://github.com/user-attachments/assets/b2c7a66e-8202-4a28-80ca-02c3a21b9a48" />

## Docker stack

```
services:
    euro-office:
        container_name: euro-office
        image: ghcr.io/euro-office/documentserver:latest
        restart: unless-stopped
        environment:
            - JWT_ENABLED=true
            - JWT_SECRET=9316adec2dd1c83cdab77777d75424e2fd000957h386ba45k92e6860g1713403
        ports:
            - 8890:80
        volumes:
            - euro-office_data:/var/lib/euro-office
            - euro-office_config:/etc/euro-office
            - euro-office_logs:/var/log/euro-office
            - ./custom-fonts:/usr/share/fonts/custom
        tty: true
        stdin_open: true

volumes:
    euro-office_data:
    euro-office_config:
    euro-office_logs:
```

