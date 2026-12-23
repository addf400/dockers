FROM nvcr.io/nvidia/pytorch:26.11-py3


# Security hardening for S360 (P1/P2) and Trivy fixable HIGH/CRITICAL findings.
# NGC 26.11 ships torch 2.15.0a0 (CUDA 13.5), which natively fixes GHSA-rrmf-rvhw-rf47 (>= 2.13.0).
# Runtime: python/torchrun training with NCCL/Gloo.
# Uninstall editable torchao before removing /opt/pytorch so no broken finder/dist-info remains.
# Removing icu-devtools also removes ICU/XML/LLVM dev packages, not runtime libraries.
RUN set -eux; \
	printf '%s\n' 'APT::Install-Recommends "0";' 'APT::Install-Suggests "0";' > /etc/apt/apt.conf.d/99no-install-recommends; \
	export DEBIAN_FRONTEND=noninteractive; \
	apt-get update; \
	apt-get remove --purge -y \
		rapidjson-dev nsight-systems-cli-2026.5.2 \
		icu-devtools nasm libpmi2-0-dev libpmi2-0t64 libslurm40t64; \
	rm -rf /usr/local/cuda-13.5/NsightSystems-cli-2026.5.2/; \
	python -m pip uninstall -y torchao; \
	rm -rf /opt/pytorch; \
	python -m pip install --no-cache-dir --upgrade \
		pip \
		'setuptools>=78.1.1' \
		'fsspec>=2026.6.0' \
		'datasets>=5.0.1' \
		'multidict>=6.9.1' \
		'Werkzeug>=3.1.9' \
		'wandb>=0.32.0' \
		'filelock>=4.3.0' \
		'onnx>=1.22.0' \
		'tornado>=6.6.1'; \
	printf '%s\n' \
		'import json, re, shutil, subprocess, sys, sysconfig' \
		'from pathlib import Path' \
		'from packaging.version import InvalidVersion, Version' \
		'canon = lambda s: re.sub(r"[-_.]+", "-", s).lower()' \
		'active = {canon(p["name"]): p["version"] for p in json.loads(subprocess.check_output([sys.executable, "-m", "pip", "list", "--format=json", "--disable-pip-version-check"], text=True))}' \
		'info_re = re.compile(r"^(?P<name>.+?)-(?P<version>[^-]+)\.(?:dist-info|egg-info)$")' \
		'def match(a, b):' \
		'    if a == b: return True' \
		'    try: return Version(a) == Version(b)' \
		'    except InvalidVersion: return False' \
		'for d in dict.fromkeys(sysconfig.get_paths()[k] for k in ("purelib", "platlib")):' \
		'    p = Path(d)' \
		'    if not p.is_dir(): continue' \
		'    groups = {}' \
		'    for entry in p.iterdir():' \
		'        m = entry.is_dir() and info_re.match(entry.name)' \
		'        if m: groups.setdefault(canon(m.group("name")), []).append((m.group("version"), entry))' \
		'    for name, items in groups.items():' \
		'        keep = active.get(name)' \
		'        if len(items) <= 1 or keep is None or not any(match(v, keep) for v, _ in items): continue' \
		'        for v, entry in items:' \
		'            if not match(v, keep): shutil.rmtree(entry)' \
	| python -; \
	apt-get remove --purge -y \
		python3-pip python3-pip-whl python3-setuptools python3-setuptools-whl python3-wheel; \
	rm -rf /usr/lib/python3/dist-packages/pip*; \
	rm -rf /usr/lib/python3/dist-packages/setuptools*; \
	rm -rf /usr/lib/python3/dist-packages/pkg_resources*; \
	rm -rf /usr/lib/python3/dist-packages/wheel*; \
	apt-get -y upgrade; \
	apt-get clean; \
	rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# The linux-libc-dev floor rejects older fixable versions; unfixed kernel-header CVEs still require rescanning.
# Check OS/Python version floors, removed vulnerable binaries, stale metadata cleanup, and training runtime.
RUN set -eux; \
	check_dpkg_ge() { \
		ver="$(dpkg-query -W -f='${Version}' "$1")"; \
		if ! dpkg --compare-versions "$ver" ge "$2"; then \
			printf '%s\n' "$1 $ver must be >= $2" >&2; \
			exit 1; \
		fi; \
		printf '%s\n' "$1: $ver"; \
	}; \
	check_dpkg_ge linux-libc-dev '6.8.0-155.155'; \
	check_dpkg_ge libc6 '2.39-0ubuntu8.13'; \
	check_dpkg_ge perl-modules-5.38 '5.38.2-3.2ubuntu0.7'; \
	check_dpkg_ge libssh-4 '0.10.6-2ubuntu0.6'; \
	check_dpkg_ge libdbus-1-3 '1.14.10-4ubuntu4.2'; \
	check_dpkg_ge gcc-13-x86-64-linux-gnu '13.3.0-6ubuntu2~24.04.2'; \
	for removed in icu-devtools nsight-systems-cli-2026.5.2; do \
		if dpkg-query -W -f='${Status}' "$removed" 2>/dev/null | grep -q 'install ok installed'; then \
			printf '%s\n' "$removed must not be installed" >&2; \
			exit 1; \
		fi; \
	done; \
	test ! -e /usr/local/cuda-13.5/NsightSystems-cli-2026.5.2/target-linux-x64/plugins/efa_metrics/nic_sampler; \
	test ! -e /opt/pytorch; \
	printf '%s\n' \
		'import re, sysconfig' \
		'from importlib.metadata import version' \
		'from pathlib import Path' \
		'from packaging.version import Version' \
		'floors = {' \
		'    "torch": "2.13.0",' \
		'    "setuptools": "78.1.1",' \
		'    "fsspec": "2026.6.0",' \
		'    "datasets": "5.0.1",' \
		'    "multidict": "6.9.1",' \
		'    "Werkzeug": "3.1.9",' \
		'    "wandb": "0.32.0",' \
		'    "filelock": "4.3.0",' \
		'    "onnx": "1.22.0",' \
		'    "aiohttp": "3.14.3",' \
		'    "mistune": "3.3.3",' \
		'    "jupyterlab": "4.6.2",' \
		'    "tornado": "6.6.1",' \
		'}' \
		'for pkg, req in floors.items():' \
		'    v = version(pkg)' \
		'    assert Version(v) >= Version(req), f"{pkg} {v} must be >= {req}"' \
		'    print(f"{pkg}: {v}")' \
		'info_re = re.compile(r"^(?P<name>.+?)-(?P<version>[^-]+)\.(?:dist-info|egg-info)$")' \
		'for d in dict.fromkeys(sysconfig.get_paths()[k] for k in ("purelib", "platlib")):' \
		'    p = Path(d)' \
		'    if not p.is_dir(): continue' \
		'    groups = {}' \
		'    for entry in p.iterdir():' \
		'        m = entry.is_dir() and info_re.match(entry.name)' \
		'        if m: groups.setdefault(re.sub(r"[-_.]+", "-", m.group("name")).lower(), []).append(entry.name)' \
		'    dupes = {k: v for k, v in groups.items() if len(v) > 1}' \
		'    assert not dupes, f"Stale duplicate metadata in {d}: {dupes}"' \
	| python -; \
	python -m pip --version; \
	python -c 'import datasets, fsspec, onnx, torch, wandb; import torch.distributed as dist; assert dist.is_available(), "torch.distributed is unavailable"; assert dist.is_nccl_available(), "NCCL backend is unavailable"; assert dist.is_gloo_available(), "Gloo backend is unavailable"; print("PyTorch:", torch.__version__, "CUDA:", torch.version.cuda)'; \
	torchrun --help >/dev/null
