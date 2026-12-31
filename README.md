# UAV-Sec: Local Cyber-Physical Attack & Defense Testbed for Drones

A modular, localhost-isolated cybersecurity simulation platform for **Unmanned Aerial Vehicles (UAVs)**. `uav_sec` pairs common drone threat vectors (**GPS spoofing**, **UDP flood DoS**, and **firmware tampering**) with practical countermeasures (**GPS anomaly detection**, **AES payload encryption**, and **TLS-secured communication**), accessible through both an interactive CLI and a Flask web dashboard.

<p align="center">
  <img src="uav_sec.svg" alt="UAV-Sec Architecture Diagram" width="90%">
</p>

---

## Capabilities

| Category | Modules | Description |
| :--- | :--- | :--- |
| **Simulated Attacks** *(Localhost only)* | GPS Spoofing · UDP Flood DoS · Firmware Modification | Reproduces telemetry injection, link saturation, and unauthorized firmware upload scenarios in an isolated `127.0.0.1` loopback environment. |
| **Defenses & Hardening** | GPS Anomaly Detection · AES Encryption · TLS Telemetry | Detects trajectory/coordinate anomalies, encrypts/decrypts command payloads with AES [2], and establishes TLS-protected client–server channels [3]. |
| **Orchestration & Audit** | Interactive CLI · Flask Web UI · Timestamped Logger | Unified control via terminal menu (`main.py`) or browser dropdown (`app.py`) with structured execution logs (`utils/logger.py`). |

---

## Repository Structure

```text
uav_sec/
├── attacks/                     # Local attack modules (GPS spoofing, UDP DoS, firmware tampering)
├── defenses/                    # Countermeasure modules (GPS anomaly detection, AES, TLS)
├── firmware_upload_simulation/  # Simulated UAV firmware upload & integrity workflow
├── utils/                       # Shared logger, configuration, and helper utilities
├── templates/                   # Flask HTML web interface templates
├── logs/                        # Runtime execution logs (generated locally)
├── certs/                       # Local self-signed TLS certs (generated via OpenSSL; not committed)
├── main.py                      # Interactive CLI entrypoint
├── app.py                       # Flask web dashboard entrypoint
├── uav_sec.svg                  # System architecture diagram (+ editable uav_sec.drawio)
├── requirements.txt             # Python dependencies
├── LICENSE                      # MIT License
└── README.md
```

---

## Installation

### 1. Clone and Create a Virtual Environment

```bash
git clone [https://github.com/gtfrans2re/uav_sec.git](https://github.com/gtfrans2re/uav_sec.git)
cd uav_sec

python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Generate Local Self-Signed TLS Certificates

For the TLS communication module, generate local certificates (kept out of version control):

```bash
mkdir -p certs
openssl req -new -x509 -days 365 -nodes \
  -subj "/CN=localhost" \
  -out certs/server.crt \
  -keyout certs/server.key
```

---

## Usage

### Interactive CLI Mode

```bash
python main.py
```

Available modules:
1. Run GPS Spoofing simulation
2. Run UDP Flood DoS simulation (`127.0.0.1`)
3. Run Firmware Modification simulation
4. Enable GPS Anomaly Detection
5. Test AES Encryption / Decryption
6. Establish TLS-Secured Communication

### Flask Web Dashboard

```bash
python app.py
```

Open `http://127.0.0.1:5000` in your browser to trigger attack and defense modules through the web interface and inspect live outputs.

---

## Isolation & Responsible Use Disclaimer

- All network, telemetry, and firmware attack modules are strictly bound to **`127.0.0.1` (localhost)** for safe, offline educational research and defensive testing.
- Every run records timestamped audit logs via `utils/logger.py` for reproducibility and post-run analysis.
- This software is intended solely for authorized research, defensive benchmarking, and cyber-physical security education.

---

## References

1. Krishna, C. G. L., & Murphy, R. R. (2017). *A Review on Cybersecurity Vulnerabilities for Unmanned Aerial Vehicles*. IEEE International Symposium on Safety, Security and Rescue Robotics (SSRR), 194–199. https://doi.org/10.1109/SSRR.2017.8088163
2. National Institute of Standards and Technology (NIST). (2001). *Advanced Encryption Standard (AES)* (FIPS PUB 197). https://doi.org/10.6028/NIST.FIPS.197
3. Rescorla, E. (2018). *The Transport Layer Security (TLS) Protocol Version 1.3* (RFC 8446). IETF. https://datatracker.ietf.org/doc/html/rfc8446

---

## Author & License

- **Author:** Francois Gonothi Toure ([@gtfrans2re](https://github.com/gtfrans2re))
- **License:** Released under the **MIT License** — see [LICENSE](LICENSE).
