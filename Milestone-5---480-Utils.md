## VSCode + Git Install

### Git Install

```
sudo apt update

sudo apt install git
```
(Already had it installed)

<img width="708" height="292" alt="{BF2C6986-F694-4389-B413-44AA5E8832AF}" src="https://github.com/user-attachments/assets/78d67628-25fa-4d4b-b569-58d8b7119dd6" />

### Git Setup

```
git config --global user.name "jnichollscyber" 
git config --global user.email "jnichollscyber@gmail.com"
cd ~
git clone "https://github.com/SYS-480-Advanced-DevOps"
ssh-keygen -t ed25519 -C "jnichollscyber@gmail.com"
cat ~/.ssh/id_ed25519.pub
```
^Copy the output of the cat command to github

<img width="1076" height="398" alt="{C500577B-A55A-4757-BFFA-542CB39A9A17}" src="https://github.com/user-attachments/assets/aa0c72b6-67a8-4f01-9b75-14928feff258" />

<img width="731" height="166" alt="{12EC0F47-0697-4EEB-A0CA-3B0D5F140831}" src="https://github.com/user-attachments/assets/694fbded-f44f-4c3f-8771-190531db7d3d" />

```
cd SYS-480-Advanced-DevOps
git remote set-url origin git@github.com:/jnichollscyber/SYS-480-Advanced-DevOps
git add .
git commit -m "Milestone 4 Scripts"
git push
```

<img width="1062" height="486" alt="{B3CA8A30-1DAE-4D70-BAFA-CF35DEDB5373}" src="https://github.com/user-attachments/assets/4e2d0baa-a4b2-4a78-ae31-ec0add227fc3" />


### Install VSCode

```
sudo snap install code --classic
```

<img width="767" height="440" alt="{25CD1DAC-6DA6-4BD8-B0D5-6354C8D45498}" src="https://github.com/user-attachments/assets/1ef3514d-719d-41e7-97c6-d42f487dc651" />

<img width="285" height="149" alt="{03A83441-A5A7-44B1-A1EE-727AC071835E}" src="https://github.com/user-attachments/assets/77c196bd-204a-4d38-ba17-b9f6ef1a8e97" />

<img width="493" height="226" alt="{0FAA416D-E19B-400C-A296-385AE525EA8B}" src="https://github.com/user-attachments/assets/e8ca62d6-eacd-4341-8931-788eda7e13b0" />

## Create New Powershell Module

### Create Modules Directory

Needs to be done in powershell

```
pwsh
mkdir modules
cd ./modules/
mkdir 480-utils
cd ./480-utils/
```

### Creates psd1 file and pushes to github

```
New-ModuleManifest -Path .\480-utils.psd1 -Author "itsmmmike" -RootModule '480-utils.psm1'
touch 480-utils.psm1
git add .
git commit -m "480-utils module created" 
git push
```