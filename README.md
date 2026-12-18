# SyncGalleryItemsUpdate

**Flask REST API for Gallery Item Updates via Protobuf & AES-CBC**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3-000000.svg)](https://flask.palletsprojects.com/)

A lightweight Python Flask API that serializes gallery item payloads with Protocol Buffers (`data_pb2.py`), encrypts payloads with AES-CBC (`pycryptodome`), and dispatches update requests. Includes `vercel.json` for serverless deployment.

> **Disclaimer:** This project is provided for educational and research purposes only. Use responsibly and in compliance with applicable platform terms.

---

## Features

- **Protobuf Serialization**: Encodes item lists using compiled `data_pb2` Protocol Buffer definitions.
- **AES-CBC Payload Encryption**: Encrypts serialized binary payloads prior to upstream transmission.
- **Serverless Ready**: Configured with `vercel.json` and `gunicorn` support.

---

## Requirements

- Python 3.10+
- Dependencies listed in `requirements.txt` (`Flask`, `requests`, `pycryptodome`, `protobuf`, `gunicorn`, `emoji`)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/lokeshpkz/SyncGalleryItemsUpdate.git
   cd SyncGalleryItemsUpdate
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run locally**
   ```bash
   python main.py
   ```

---

## API Endpoints

### Health Check
`GET /`
- Returns `200 OK` (`API is Alive with new!`).

### Add Gallery Items
`POST /add-items`

Request body (`application/json`):
```json
{
  "access_token": "<your_access_token>",
  "item_ids": [101, 102, 103]
}
```
*(Note: `item_ids` requires 15 item IDs as validated by `main.py`.)*

---

## Contributing & Security

- Review [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before contributing.
- Report security issues privately via [SECURITY.md](SECURITY.md).

## License

Licensed under the [MIT License](LICENSE).
