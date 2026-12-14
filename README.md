
![App_Overview](https://github.com/user-attachments/assets/6a11e863-a45e-47d3-903d-8fb5bc260cd2)



# ProteusAI
ProteusAI is a library for machine learning-guided protein design and engineering. 
The library enables workflows from protein structure prediction, the prediction of 
mutational effects-, and zero-shot prediction of mutational effects.
The goal is to provide state-of-the-art machine learning for protein engineering in a central library.

ProteusAI is primarily powered by [PyTorch](https://pytorch.org/get-started/locally/), 
[scikit-learn](https://scikit-learn.org/stable/), 
and [ESM](https://github.com/facebookresearch/esm) protein language models. 

Cite our preprint [here](https://www.biorxiv.org/content/10.1101/2024.10.01.616114v1). 


Test out the ProteusAI web app [proteusai.bio](http://proteusai.bio/)

## Getting started

----
The commands used below are tested on Ubuntu 20.04. Some tweaks may be needed for other OS.

The project is managed with [pixi](https://pixi.sh), which replaced conda for environment
management (the old `environment.yml`/`proteusEnvironment.yml` are kept under `temp/` purely
for reference). pixi resolves two kinds of dependencies into one lockfile: conda-forge packages
(for things with native binaries, like `openmm`/`pdbfixer`) and PyPI packages (everything else,
including `torch`, `torch-geometric` and `torch-scatter`, which are pulled from PyTorch's/PyG's
own wheel indexes to match the exact torch build).

Install pixi (one-time, per machine):
```bash
curl -fsSL https://pixi.sh/install.sh | sh
```

Clone the repository and cd to ProteusAI:
```bash
git clone https://github.com/jonfunk21/ProteusAI.git
cd ProteusAI 
```

Install the environment (CPU by default):
```bash
pixi install
```

This creates an isolated environment under `.pixi/` and installs `proteusAI` itself as an
editable package, so local changes under `src/proteusAI` are picked up immediately without
reinstalling. Run anything inside the environment with `pixi run`:
```bash
pixi run python -c "import proteusAI as pai; print(pai.__version__)"
pixi run test     # pytest tests
pixi run lint     # ruff check .
pixi run format   # black .
pixi run app      # launches the Shiny app (app/app.py)
```

## GPU support
A separate `gpu` environment pulls CUDA 12.1 builds of `torch`/`torch-geometric`/`torch-scatter`
instead of the CPU ones:
```bash
pixi install -e gpu
pixi run -e gpu python ...
```
Use this if you want to take full advantage of GPUs for the Design module. This machine's
lockfile entry is resolved but not runtime-tested without an actual GPU present — verify on a
CUDA-capable host before relying on it.

If you have acces to GPUs you can run ESM-Fold. Unfortunately the installation of 
openfold can be unstable for some people. Please follow installation instructions
on of the [ESM repository](https://github.com/facebookresearch/esm) and use 
the discussions in the issues section for help.

### Setting shiny server

Install Shiny Server on Ubuntu 18.04+ (the instructions for other systems are availabe at <a href="https://posit.co/download/shiny-server/?_gl=1*1mdig69*_ga*MTQ1ODYyNTEzMC4xNzE5ODQwMDQy*_ga_8QJS108GF1*MTcxOTg0Mzg4MC4yLjEuMTcxOTg0Mzg4My4wLjAuMA..*_ga_2C0WZ1JHG0*MTcxOTg0Mzg4MC4yLjEuMTcxOTg0Mzg4My4wLjAuMA.." target="_blank">posit.co</a>, please skip the section about R Shiny packages installation) with the following commands:
```bash
sudo apt-get install gdebi-core
wget https://download3.rstudio.org/ubuntu-18.04/x86_64/shiny-server-1.5.22.1017-amd64.deb
sudo gdebi shiny-server-1.5.22.1017-amd64.deb
```

Edit the default config file `/etc/shiny-server/shiny-server.conf` for Shiny Server (the `sudo` command or root privileges are required):
```bash
# Use python from the pixi environment to run Shiny apps
python /home/proteus_developer/ProteusAI/.pixi/envs/default/bin/python;

# Instruct Shiny Server to run applications as the user "shiny"
run_as shiny;

# Never delete logs regardless of the their exit code
preserve_logs true;

# Do not replace errors with the generic error message, show them as they are
sanitize_errors false;

# Define a server that listens on port 80
server {
  listen 80;

  # Define a location at the base URL
  location / {

    # Host the directory of Shiny Apps stored in this directory
    site_dir /srv/shiny-server;

    # Log all Shiny output to files in this directory
    log_dir /var/log/shiny-server;

    # When a user visits the base URL rather than a particular application,
    # an index of the applications available in this directory will be shown.
    directory_index on;
  }
}
```
Restart the shiny server with the following command to apply the server configuration changes:
```bash
sudo systemctl restart shiny-server
```
If you deploy the app on your local machine, be sure that the port 80 is open and not blocked by a firewall. You can check it with `netstat`:
```bash
nc <your-ip-address> 80
```
If you deploy the app on your Azure Virtual Machine (VM), please add an Inbound Port rule in the <i>Networking - Network Settings</i> section on Azure Portal. Set the following properties:
```yaml
Source: Any
Source port ranges: *
Destination: Any
Service: HTTP
Destination port ranges: 80
Protocol: TCP
Action: Allow
```
Other fields can beleaft as they are by default.

Finally, create symlinks to your app files in the default Shiny Server folder `/srv/shiny-server/`:

```bash
sudo ln -s /home/proteus_developer/ProteusAI/app/app.py /srv/shiny-server/app.py
sudo ln -s /home/proteus_developer/ProteusAI/app/logo.png /srv/shiny-server/logo.png
```
If everything has been done correctly, you must see the application index page available at `http://127.0.0.1` (if you deploy your app locally) or at `http://<insert-your-public-VM-IP-address-here>` (if you deploy your app on an Azure VM). Additionally, the remote app can still be available in your local browser (the Shiny extension in Visual Studio must be enabled) if you run the following terminal command on the VM:
```bash
/home/proteus_developer/ProteusAI/.pixi/envs/default/bin/python -m shiny run --port 33015 --reload --autoreload-port 43613 /home/proteus_developer/ProteusAI/app/app.py
```
If you get warnings, debug or "Disconnected from the server" messages, it is likely due to: 
- absent python modules,
- updated versions of the current python modules, 
- using relative paths instead of absolute paths (Shiny Server sees relative paths as starting from `/srv/shiny-server/` folder) 
or 
- logical errors in the code. 

In order to debug the application, see what is written in the server logs under `/var/log/shiny-server` (the log_dir parameter can be reset in the Shiny Server instance config file `/etc/shiny-server/shiny-server.conf`).

### Note on permissions:
The app may give some problems due to directories not having permissions to create directories or load files to certain directories. When this happen, a solution found was to use  the following:

```bash
chmod 777 directory_name
```

