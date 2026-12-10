# ЛР №6 — SSL/TLS Client–Server Demo (поради)

> Це **поради**, а не інструкція. Можливі неточності; звіряйтеся з офіційними мануалами.

## Вимоги
- Python 3.10+
- OpenSSL у системі (для скрипта генерування сертифікатів)
- `pip install -r requirements.txt`

## Кроки
```bash
# 0) Сертифікати (локальний CA → серверний серт)
bash scripts/gencerts.sh

# 1) Запустити сервер (TLS, логування)
python server.py --host 127.0.0.1 --port 8443 --cert certs/server.crt --key certs/server.key --ca certs/ca.crt

# 2) Клієнт: автентифікація та надсилання повідомлення
python client.py --host 127.0.0.1 --port 8443 --ca certs/ca.crt --user alice --password secret --msg "hello TLS"

# 3) Перевірка TLS-параметрів і логів
python analyze_logs.py logs/server.jsonl
```

## Опційно: mTLS
Додайте опції `--require-client-cert` для сервера і `--cert client.crt --key client.key` для клієнта (скрипт створює і клієнтські сертифікати).
