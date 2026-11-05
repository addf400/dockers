FROM nvcr.io/nvidia/pytorch:26.02-py3


# Python version floors below come from the vulnerability scan.
# Runtime: python/torchrun training with NCCL/Gloo.
# Purge unused NASM, Slurm/PMI2 and distro pip wheel packages with ESM-only fixes.
# Removing ICU tools also removes ICU/XML/LLVM development packages, not runtime libraries.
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
	python -m pip install --no-cache-dir --force-reinstall --ignore-installed requests black 'setuptools>=78.1.1' Werkzeug 'aiohttp>=3.14.3' 'mistune>=3.3.3' 'jupyterlab>=4.6.2' notebook filelock fonttools jaraco.context urllib3 wheel protobuf nbconvert pygments 'tornado>=6.5.8' 'msgpack>=1.2.1' uv pillow pytest; \
	site_pkgs="$(python -c "import sysconfig; print(sysconfig.get_paths()['purelib'])")"; \
	pkg_list="requests black setuptools Werkzeug aiohttp mistune jupyterlab notebook filelock fonttools jaraco.context urllib3 wheel protobuf nbconvert pygments tornado msgpack uv pillow pytest aiohappyeyeballs anyio async-lru attrs beautifulsoup4 bleach certifi charset-normalizer click debugpy decorator idna ipykernel ipython jedi json5 jsonpointer jupyter-client jupyter-events jupyter-lsp jupyter-server matplotlib-inline nbclient packaging parso pathspec platformdirs prometheus-client propcache python-json-logger rpds-py six soupsieve tinycss2 traitlets typing-extensions tzdata wcwidth yarl"; \
	for pkg in $pkg_list; do \
		ver="$(python -m pip show "$pkg" 2>/dev/null | awk '/^Version: /{print $2}')"; \
		[ -n "$ver" ] || continue; \
		pat="$(printf '%s' "$pkg" | tr '.-' '__')"; \
		find "$site_pkgs" -maxdepth 1 -type d -name "${pat}-*.dist-info" ! -name "${pat}-${ver}.dist-info" -exec rm -rf {} +; \
	done; \
	apt-get remove --purge -y \
		icu-devtools nasm libpmi2-0-dev libpmi2-0t64 libslurm40t64 \
		python3-pip python3-pip-whl python3-setuptools python3-wheel; \
	rm -rf /usr/lib/python3/dist-packages/pip*; \
	rm -rf /usr/lib/python3/dist-packages/setuptools*; \
	rm -rf /usr/lib/python3/dist-packages/pkg_resources*; \
	rm -rf /usr/lib/python3/dist-packages/wheel*; \
	apt-get -y upgrade; \
	apt-get clean; \
	rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# The linux-libc-dev floor rejects the scanned version; it is not a confirmed CVE fix.
# Check version floors and that package removal preserves the training launcher and Python pip.
RUN set -eux; \
	linux_libc_version="$(dpkg-query -W -f='${Version}' linux-libc-dev)"; \
	if ! dpkg --compare-versions "$linux_libc_version" gt '6.8.0-146.146'; then \
		printf '%s\n' "linux-libc-dev $linux_libc_version must be > 6.8.0-146.146 (CVE remediation still requires a rescan)" >&2; \
		exit 1; \
	fi; \
	python -c 'from importlib.metadata import version; from packaging.version import Version; v = version("setuptools"); assert Version(v) >= Version("78.1.1"), f"setuptools {v} must be >= 78.1.1"; print("setuptools:", v)' && \
	python -m pip --version && \
	python -c 'import torch; import torch.distributed as dist; assert dist.is_available(), "torch.distributed is unavailable"; assert dist.is_nccl_available(), "NCCL backend is unavailable"; assert dist.is_gloo_available(), "Gloo backend is unavailable"; print("PyTorch:", torch.__version__)' && \
	torchrun --help >/dev/null
