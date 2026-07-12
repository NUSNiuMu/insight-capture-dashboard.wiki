# Jetson 主机环境准备（使用者路径，机器上没有源码）

配套文档：[docs/DEPLOYMENT.md §3.2](https://github.com/NUSNiuMu/insight-capture-dashboard/blob/deploy/jetson-nx/docs/DEPLOYMENT.md#32-使用者路径拿到部署包--镜像-tar机器上没有源码)。
`update.sh` 假设 docker 已经能跑，不负责装这一层——全新出厂设备第一次装机时，
先用下面这几条命令逐项核对/装好，再回去跑 `update.sh`。

这一页放 wiki 而不是仓库文档，是因为内容是"一次性宿主机 OS 层准备"，跟当前
发布的代码版本无关（不像 `docs/DEPLOYMENT.md` 主体那样要跟脚本行为保持同步）。

## 前提清单

需要满足：JetPack 6.x、已装 docker、已装 nvidia-container-runtime 并注册进 docker、
当前用户在 `docker` 组里。

```bash
# 1. JetPack 版本——R36.x 对应 JetPack 6.x（R36.4 = 6.2.x），R35.x 是 JetPack 5，不满足要求
cat /etc/nv_tegra_release

# 2. docker 是否已装
command -v docker || sudo apt update && sudo apt install -y docker.io

# 3. NVIDIA container runtime 是否已注册进 docker（"Runtimes:" 一行里要有 nvidia）
docker info 2>/dev/null | grep "Runtimes:"
# 没有就装：
sudo apt install -y nvidia-container-toolkit && sudo systemctl restart docker
# JetPack 出厂镜像通常已经带了这个包和 /etc/docker/daemon.json 里的 nvidia 运行时项，
# 走到这一步要装的情况不多见，遇到了大概率是精简过的出厂镜像或手动裁过包。

# 4. 当前用户在不在 docker 组（不在的话 docker 命令要 sudo 才能跑，run_dashboard.sh 等脚本没加 sudo 会直接报权限错）
groups | tr ' ' '\n' | grep -qx docker && echo "already in docker group" || {
    sudo usermod -aG docker "$USER"
    echo "已加入 docker 组，重新登录一次 shell（或重启）让组权限生效"
}
```

## 有源码时的替代路径

如果这台设备反而能拿到源码（走开发者路径），不用照抄上面的命令逐条手动核对——
`scripts/setup_host.sh` 跑的是同一套检查（见其 `# ── 1. docker + NVIDIA runtime ──`
一节），缺什么会明确报错指出该装什么。详见 `docs/DEPLOYMENT.md` §3.1。
