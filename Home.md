* [Installation](https://github.com/Open-Book-Genome-Project/TheBestBookOn.com#installation)
* [Running a Dev Server](https://github.com/Open-Book-Genome-Project/TheBestBookOn.com/wiki#Running-a-Dev-Server)
* [Technical Overview](https://github.com/Open-Book-Genome-Project/TheBestBookOn.com/wiki/Developer-Overview)

# Running a Dev Server

Contributors may be given access to a development server on thebestbookon.com. Each contributor will be allocated their own port e.g. `54321`. The code for `TheBestBookOn.com` will live in their home directory. To start the server:

1. Get an account (within `bestbook` group) on server.openjournal.foundation (ask @mekarpeles to setup: i.e. `adduser` and `cp -R /var/www/TheBestBookOn.com /home/user/` )
2. Change your `passwd` and confirm you can login via `ssh -A user@server.openjournal.foundation`
3. activate py3 virtualenv using: `source ~/py3venv/bin/activate`
4. install dependencies using `pip install ~/TheBestBookOn.com/requirements.txt`
5. update your server config in `~/TheBestBookOn.com/bestbook/configs/settings.cfg` to choose a free port (e.g. `5432[0-9]`)
6. run the server: python ~/TheBestBookOn.com/bestbook/app.py
7. access the website by navigating to to `http://thebestbookon.com:5432[0-9]`

## Editing Files Remotely with VSCode

Edit your the Remote Development Extension following https://code.visualstudio.com/docs/remote/ssh

1. Launch vscode normally
2. Click on the "Remote Explorer" icon in the left vertical sidebar. This icon slides open a left vertical menu bar with a title of SSH TARGETS. On the title bar row, there is a + for "Add New" (which shows up when one hovers)
3. Click "Add New" to invoke a popup at the top-center of VS code prompting for "Enter SSH Connection Command". I added: `ssh -A mek@server.openjournal.foundation` and when it asked me for the SSH configuration file to update I choose `/home/mek.ssh/config` -- though this may vary by operating system. A box pops up in the lower right hand corner which confirmed: "Host added!" and there's a blue button which says, "Connect".
3. Click the blue button to "Connect". You will be prompted for a password all the way at the top-bar and shown output at the bottom terminal. Once connected, I see a terminal in the bottom right panel and an explorer in the left vertical menu which says has a blue "Open Folder" button.
4. Click blue "Open Folder" button, you will be shown top-center a prompt to choose/browse-for the right directory which for me is `/home/mek/TheBestBookOn.com/` and click the corresponding "OK" blue button.
5. You should see your files populate in the left side menu bar.

