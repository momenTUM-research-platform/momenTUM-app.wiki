# Everything about the setup of the backend

## Connecting

Connect via ssh to either `http://tuspl22-momentum.srv.mwn.de` or `http://138.246.225.124`. Note that you must be connected to the private TUM network, either through a VPN or eduroam.

## Architecture
The backend's code can be found in the [JSON-maker repository](https://github.com/TUMChronobiology/momenTUM-json-maker). It consists of multiple services in the form of docker containers which are orchestrated using docker-compose. At the moment, the following services exist: 
- The JSON-maker frontend, written in React + TypeScript
- The JSON-maker server, written in JavaScript with Express as the web-server
- The Redcap-API, written in Python which aggregates and funnels logs from the app to redcap
- [NGINX proxy manager](https://github.com/NginxProxyManager/nginx-proxy-manager), which offers a graphical user interface to configure routing of subdirectories to the specific services. At the moment, `/api` leads to the JSON-maker backend while `/redcap` redirects to the RedCap api. 

## Shared session

If you need a persistent server session, you can connect to a shared tmux server via `wemux attach`. This session is accessible to all users added in the wemux config file at `/usr/local/etc/wemux.conf` under `host_list`. Once in the session, all tmux works as usual, see [this](https://www.hostinger.com/tutorials/tmux-beginners-guide-and-cheat-sheet/) for the most common commands. 

## SSL
The ssl-certificate is set up with certbot and should renew automatically. Used these instructions: https://certbot.eff.org/instructions?ws=apache&os=ubuntufocal


 