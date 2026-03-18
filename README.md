Replay preview tanpa kirim ke API (dry-run):

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --signal-type syscall \
    --dry-run \
    --format json
```
# KernSight

KernSight adalah platform observability berbasis eBPF dengan fokus pada dua produk inti:

- **Tools** untuk operator (agent + CLI + API service)
- **SDK** untuk developer agar mudah menambah parser, rule, dan integrasi

Web UI direncanakan sebagai lapisan presentasi yang mengonsumsi API yang sama (bukan akses langsung ke kernel).

## Kenapa nama ini

- **Kern**: menegaskan observability dari level kernel Linux
- **Sight**: menekankan visibilitas real-time lintas network, syscall, process, dan resource
- Mudah dipakai untuk branding produk: `KernSight Agent`, `KernSight SDK`, `KernSight UI`

## Target produk

1. **KernSight Agent** (Rust + eBPF)
2. **KernSight CLI**
3. **KernSight SDK**
4. **KernSight API**
5. **KernSight Web UI** (fase lanjutan)

## Struktur repo

```
.
├── Cargo.toml
├── README.md
├── docs
│   ├── PROJECT_PLAN.md
│   └── EBPF_BUILD.md
├── ebpf
│   └── kernsight-ebpf
├── scripts
│   └── build-ebpf.sh
└── crates
    ├── kernsight-agent
    ├── kernsight-api
    ├── kernsight-cli
    └── kernsight-sdk
```

## Quick start

```bash
cargo check
```

Dokumen utama scope, arsitektur, dan roadmap ada di `docs/PROJECT_PLAN.md`.

## Agent execve probe (Aya)

Validasi tracepoint kernel:

```bash
cargo run -p kernsight-agent -- --probe-execve
```

Attach probe nyata dengan file objek eBPF:

```bash
cargo run -p kernsight-agent -- --probe-execve --bpf-object /path/to/execve.bpf.o
```

Emit sample events sebagai JSONL:

```bash
cargo run -p kernsight-agent -- --emit-jsonl
```

Push sample events ke API ingest endpoint:

```bash
cargo run -p kernsight-agent -- --push-api http://localhost:8080
```

Push sample events dengan token ingest:

```bash
cargo run -p kernsight-agent -- --push-api http://localhost:8080 --push-token your-token
```

Push dengan retry/backoff untuk handle `429/5xx`:

```bash
cargo run -p kernsight-agent -- \
    --push-api http://localhost:8080 \
    --push-token your-token \
    --push-retries 5 \
    --push-backoff-ms 250 \
    --push-max-backoff-ms 5000
```

Simpan event gagal kirim ke dead-letter file:

```bash
cargo run -p kernsight-agent -- \
    --push-api http://localhost:8080 \
    --push-token your-token \
    --dead-letter-path ./artifacts/agent-dead-letter.jsonl
```

Replay dead-letter events ke API:

```bash
cargo run -p kernsight-agent -- \
    --push-api http://localhost:8080 \
    --push-token your-token \
    --replay-dead-letter ./artifacts/agent-dead-letter.jsonl
```

Replay dan hapus file jika semua event sukses dikirim:

```bash
cargo run -p kernsight-agent -- \
    --push-api http://localhost:8080 \
    --push-token your-token \
    --replay-dead-letter ./artifacts/agent-dead-letter.jsonl \
    --replay-remove-on-success
```

Replay dead-letter via CLI:

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --api http://localhost:8080 \
    --token your-token \
    --retries 3 \
    --backoff-ms 250 \
    --max-backoff-ms 5000
```

Replay dead-letter dengan output summary JSON:

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --api http://localhost:8080 \
    --token your-token \
    --format json
```

Replay selektif berdasarkan jenis sinyal (lebih aman untuk file besar):

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --signal-type syscall \
    --api http://localhost:8080 \
    --token your-token \
    --format json
```

Replay dead-letter dan tulis summary ke file/artifact:

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --api http://localhost:8080 \
    --token your-token \
    --format json \
    --output ./artifacts/replay-summary.json
```

Replay dead-letter dengan summary ke stdout eksplisit:

```bash
cargo run -p kernsight-cli -- dead-letter replay \
    --file ./artifacts/agent-dead-letter.jsonl \
    --api http://localhost:8080 \
    --token your-token \
    --format json \
    --output -
```

Inspect dead-letter via CLI:

```bash
cargo run -p kernsight-cli -- dead-letter inspect \
    --file ./artifacts/agent-dead-letter.jsonl \
    --reasons-limit 5
```

Inspect dead-letter dalam format JSON:

```bash
cargo run -p kernsight-cli -- dead-letter inspect \
    --file ./artifacts/agent-dead-letter.jsonl \
    --reasons-limit 5 \
    --json
```

Inspect dead-letter dengan selector format eksplisit:

```bash
cargo run -p kernsight-cli -- dead-letter inspect \
    --file ./artifacts/agent-dead-letter.jsonl \
    --reasons-limit 5 \
    --format json
```

Simpan output inspect ke file (untuk CI/artifact):

```bash
cargo run -p kernsight-cli -- dead-letter inspect \
    --file ./artifacts/agent-dead-letter.jsonl \
    --reasons-limit 5 \
    --json \
    --output ./artifacts/dead-letter-summary.json
```

Tulis output inspect ke stdout eksplisit (berguna untuk pipeline script):

```bash
cargo run -p kernsight-cli -- dead-letter inspect \
    --file ./artifacts/agent-dead-letter.jsonl \
    --reasons-limit 5 \
    --format json \
    --output -
```

Attach probe + push lifecycle events periodik ke API:

```bash
cargo run -p kernsight-agent -- \
    --probe-execve \
    --bpf-object ./artifacts/execve.bpf.o \
    --push-api http://localhost:8080 \
    --probe-heartbeat-sec 10
```

Panduan lengkap: `docs/AGENT_EXECVE_PROBE_SETUP.md`.

Membuat artifact eBPF: lihat `docs/EBPF_BUILD.md`.

## API quick checks

Jalankan API:

```bash
cargo run -p kernsight-api
```

Jalankan API dengan auth token ingest:

```bash
KERNSIGHT_INGEST_TOKEN=your-token cargo run -p kernsight-api
```

Jalankan API dengan auth token + rate limit ingest:

```bash
KERNSIGHT_INGEST_TOKEN=your-token \
KERNSIGHT_INGEST_RATE_LIMIT_PER_MIN=60 \
cargo run -p kernsight-api
```

Query events (paginated):

```bash
curl "http://localhost:8080/v1/events?signal_type=syscall&page=1&page_size=10"
```

Status API runtime:

```bash
curl "http://localhost:8080/v1/status"
```

Stream events (SSE):

```bash
curl -N "http://localhost:8080/v1/events/stream"
```

Ingest event runtime:

```bash
curl -X POST "http://localhost:8080/v1/events/ingest" \
    -H "content-type: application/json" \
    -d '{"ts_unix_ns":1742273600000000000,"host_id":"local-dev-host","signal_type":"Syscall","process":null,"payload":{"Process":{"action":"execve","exit_code":null}}}'
```
