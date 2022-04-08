# Everything about the setup of the backend

## Connecting

Connect via ssh to either `http://tuspl22-momentum.srv.mwn.de` or `http://138.246.225.124` 

## Apache
We use apache2 to serve the static & php files
The configuration file is stored at `/etc/apache2/apache2.conf`
The server is rooted in `/var/www/` and publicly accessible files are stored in the `html` directory while the private `data.txt` file is located in the `momenTUM` folder. 

## Shared session

If you need a persistent server session, you can connect to a shared tmux server via `wemux attach`. This session is accessible to all users added in the wemux config file at `/usr/local/etc/wemux.conf` under `host_list`. Once in the session, all tmux works as usual, see [this](https://www.hostinger.com/tutorials/tmux-beginners-guide-and-cheat-sheet/) for the most common commands. 

## SSL
The ssl-certificate is set up with certbot and should renew automatically. Used these instructions: https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal


 