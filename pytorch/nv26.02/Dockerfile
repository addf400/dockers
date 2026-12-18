FROM nvcr.io/nvidia/pytorch:26.02-py3


# Python version floors below come from the vulnerability scan (AMLT/S360).
# Runtime: python/torchrun training with NCCL/Gloo.
# Purge unused NASM, Slurm/PMI2 and distro pip wheel packages with ESM-only fixes.
# Removing ICU tools also removes ICU/XML/LLVM development packages, not runtime libraries.
# Note: GHSA-rrmf-rvhw-rf47 (torch >= 2.13.0) cannot be safely fixed by pip in 26.02-py3
# because NGC 26.02 uses CUDA 13.1 with no official cu131 PyTorch wheel and compiled NGC
# extensions depend on the bundled torch ABI. Use pytorch/nv26.11/Dockerfile for that fix.
RUN set -eux; \
	printf '%s\n' 'APT::Install-Recommends "0";' 'APT::Install-Suggests "0";' > /etc/apt/apt.conf.d/99no-install-recommends; \
	export DEBIAN_FRONTEND=noninteractive; \
	apt-get update; \
	apt-get remove --purge rapidjson-dev -y; \
	apt-get remove --purge nsight-systems-cli-2026.1.1 -y; \
	rm -rf /usr/local/cuda-13/NsightSystems-cli-2026.1.1/; \
	rm -rf /opt/pytorch; \
	python -m pip install --no-cache-dir --upgrade pip 'setuptools>=78.1.1'; \
	python -m pip install --no-cache-dir --ignore-installed wheel; \
	python -m pip uninstall -y aiohttp onnx; \
	python -m pip install --no-cache-dir --force-reinstall --ignore-installed requests black 'setuptools>=78.1.1' 'Werkzeug>=3.1.9' 'multidict>=6.9.1' 'aiohttp>=3.14.3' 'mistune>=3.3.3' 'jupyterlab>=4.6.2' notebook 'filelock>=4.3.0' fonttools jaraco.context urllib3 wheel protobuf nbconvert pygments 'tornado>=6.6.1' 'msgpack>=1.2.1' uv pillow pytest; \
	python -m pip install --no-cache-dir --upgrade 'fsspec>=2026.6.0' 'datasets>=5.0.1' 'huggingface-hub<2.0,>=1.31.0'; \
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
		icu-devtools nasm libpmi2-0-dev libpmi2-0t64 libslurm40t64 \
		python3-pip python3-pip-whl python3-setuptools python3-setuptools-whl python3-wheel; \
	rm -rf /usr/lib/python3/dist-packages/pip*; \
	rm -rf /usr/lib/python3/dist-packages/setuptools*; \
	rm -rf /usr/lib/python3/dist-packages/pkg_resources*; \
	rm -rf /usr/lib/python3/dist-packages/wheel*; \
	apt-get -y upgrade; \
	apt-get clean; \
	rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# The linux-libc-dev floor rejects older fixable versions; unfixed kernel-header CVEs still require rescanning.
# Check OS/Python version floors, stale metadata cleanup, and that training launcher and pip remain intact.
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
	if dpkg-query -W -f='${Status}' icu-devtools 2>/dev/null | grep -q 'install ok installed'; then \
		printf '%s\n' 'icu-devtools must not be installed' >&2; \
		exit 1; \
	fi; \
	printf '%s\n' \
		'import re, sysconfig' \
		'from importlib.metadata import version' \
		'from pathlib import Path' \
		'from packaging.version import Version' \
		'floors = {"setuptools": "78.1.1", "fsspec": "2026.6.0", "datasets": "5.0.1", "multidict": "6.9.1", "Werkzeug": "3.1.9", "filelock": "4.3.0", "tornado": "6.6.1"}' \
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
	python -c 'import datasets, fsspec, torch; import torch.distributed as dist; assert dist.is_available(), "torch.distributed is unavailable"; assert dist.is_nccl_available(), "NCCL backend is unavailable"; assert dist.is_gloo_available(), "Gloo backend is unavailable"; print("PyTorch:", torch.__version__)'; \
	torchrun --help >/dev/null
