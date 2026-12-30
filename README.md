# Eisfeld

Rank English research abstracts against a German climate question. Inspect which translated concepts move each source up the list.

[Open Eisfeld](https://winterlabs.srv1165436.hstgr.cloud/eisfeld/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/eisfeld/watch.html) · [Read the project notes](projects/eisfeld/README.md)

[![Eisfeld film poster](projects/eisfeld/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/eisfeld/watch.html)

Built for [ClimateCheck 2027 · German retrieval](https://nfdi4ds.github.io/nslp-sdp-2027/docs/climatecheck_shared_task.html). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/eisfeld/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/eisfeld/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py eisfeld
```

To test the hosted app and film playback, run `python test/flows.py eisfeld --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/eisfeld/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/projects/eisfeld/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/13cacecd8fa3fef98d2916a39995440928a303d0/motion/eisfeld) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/eisfeld.mp4). The film’s SHA-256 digest is `bcc3c83a781ae71d162544356b093176d18d79ea5bf42d2bdddc883b7679f8b1`.
