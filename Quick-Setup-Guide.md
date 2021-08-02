# gitea-rpiz Quick Setup Guide

> *A fast guide for pro users.*

-----

- Ensure your drives are mounted.

1. Download the setup scripts:

	    sudo wget https://github.com/trainingmode/gitea-rpiz/releases/download/1.0/gitea-rpiz.zip
	    sudo unzip gitea-rpiz.zip && sudo rm gitea-rpiz.zip

2. Run the setup and follow the prompts:

	    cd gitea-rpiz
	    bash gitea-rpiz.sh install

3. Install a custom license:

	    bash gitea-rpiz.sh custom license
	    /home/pi/gitea-rpiz/custom/MIT License

4. Install a menu lanucher:

	    bash gogs-rpiz.sh custom launcher
	    GITEA BACKUP
