# VIDI Playout BalthasarLive install

## Install Template/Fill engine server
* Install stock [CasparCG 2.0.7](http://www.casparcg.com/download) on Windows 7 server (e.g. in C:\Server)


* Build branch [BalthasarLive](https://github.com/MeditProfi/Server/tree/BalthasarLive) from the [MeditProfi fork of the CasparCG Server](https://github.com/MeditProfi/Server) or download binary version 1.7.11_fixHTML [here](http://kb.meditprofi.ru/media/shared/downloads/casparcg_balthasar_1.7.11_fixHTML.exe.gz) (md5: 329b2ce0ea39175378ad87276509046e). Replace stock v2.0.7 casparcg.exe with BalthasarLIVE casparcg.exe, that you've built or downloaded


* Build patched [mplayer](https://github.com/MeditProfi/mplayer) or download pre-built binary version [here](http://kb.meditprofi.ru/media/shared/downloads/mplayer.exe.gz) (md5: 65625e403029bc597402cf231373c21a). Place mplayer.exe to `mplayer/` subdir of the CasparCG server (e.g. C:\Server\mplayer\)


* Clone [BalthasarLiveDirector](https://github.com/MeditProfi/BalthasarLiveDirector) repository, and copy all files & folders from `caspar/` subfolder to your CasparCG installation.

* There are 3 zero-sized media placeholder-files in the `caspar/media/` folder. Download [BalthasarLive demo media files](https://github.com/MeditProfi/docs/wiki/BalthasarLiveMedia) and replace existing placeholder-files with ones you've downloaded.

  You can certainly use your own media files, but transit.mov should either be the same duration (about 40 frames), or you'll have to manually fix the timeouts in macro-files and configuration – so that the switching is performed exactly at the moment when the screen is fully covered by the transition video.

  Filenames must match placeholders names:

  | filename         | description                                                         |
  |------------------|---------------------------------------------------------------------|
  | bkg_enter.mov    | entry part of the background video to display under windows         |
  | bkg_loop.mov     | looped background video to display under windows (when appropriate) |
  | transit_1sec.mov | played when going ON-AIR (from CUED to TAKEN) or back               |


* __For Fill engine__ (fullscreen RTMP + audio output server) – change the content of the `macro/startup.amcp` to:
    ```
    macro audio init
    ```

## Install IP-Streams Multiview server

To receive and playout LIVE streams with VIDI Playout BalthasarLive Director you will need:
* one or more [nginx](http://nginx.org/) servers with [nginx-rtmp-module](https://github.com/arut/nginx-rtmp-module), configured to allow publishing on certain RTMP applications
* [VIDI IP-Streams Multiview server](https://github.com/MeditProfi/IPStreamsMultiview), allowing simultaneous preview and control of all incoming IP streams within comprehensive web-based multi-viewer interface with predefined slots for each stream.

You can use any Linux distro you like, but at the moment this manual covers CentOS 6.x install only.


* download, build and install [nginx](http://nginx.org/) with [nginx-rtmp-module](https://github.com/arut/nginx-rtmp-module), or use provided [binary RPM](http://yum.meditprofi.ru/EL/6/x86_64/nginx-rtmp-1.8.0-1.el6.mp.x86_64.rpm) for CentOS-6.x. We tested nginx-1.8.0 for this purpose.


* clone [VIDI IP-Streams Multiview server](https://github.com/MeditProfi/IPStreamsMultiview) repository and place it into `/srv/www/multiview` folder on your nginx-rtmp server


* use provided `/srv/www/multiview/nginx_conf_exapmle/srv-1/` configuration example to configure your nginx-rtmp instance


* alter `/srv/www/multiview/server/mvw-server.json` configuration file – make sure __Servers__ keys correspond to your nginx-rtmp server FQDN or IP-address


* install `/srv/www/multiview/conf/etc/init.d/mvw-server` to `/etc/init.d/` and enable `mvw-server` service autostart


## Install BalthasarLive Director server

For VIDI Playout BalthasarLive Director server you'll need CentOS-6.x. You can use any Linux distro you like, but at the moment this manual covers CentOS 6.x install only.

(as root)
* install [nginx](http://nginx.org/) http server. Make sure it starts on boot.


* install [daemontools](http://cr.yp.to/daemontools.html). For CentOS-6.x you can use this [rpm](http://yum.meditprofi.ru/EL/6/x86_64/daemontools-0.76-1.el6.x86_64.rpm). You may need to reboot the server after installing daemontools in order to have `supervise` service up-and-running.


* install [spawn-fcgi](https://github.com/lighttpd/spawn-fcgi). There is a corresponding RPM package in the EPEL repository. To enable EPEL repository follow these [instructions](http://www.tecmint.com/how-to-enable-epel-repository-for-rhel-centos-6-5/).
  ```
  yum install spawn-fcgi
  ```

* install Perl & required Perl modules:
  ```
  yum install -y perl \
                 perl-libwww-perl \
                 perl-FCGI \
                 perl-XML-LibXML \
                 perl-JSON-XS \
                 perl-MLDBM
  ```

* run `cpan`, use default config (press ENTER for all questions)

* install more Perl modules from CPAN:
  ```
  cpan Getopt::Long
  cpan Log::Handler
  ```

* clone repository folder to server and cd into it

* install software to `/var/www/btlctl`
  ```
  # install
  [ -d /var/www/btlctl ] || mkdir -p /var/www/btlctl
  cp -r btlctl/src/* /var/www/btlctl/

  # make and locally install perl XS module
  /var/www/btlctl/src/make_modules.pl

  # daemon-tools init script
  cp -r btlctl/redist/etc/service/btlctl-fcgi /etc/service/
  mkdir /var/run/mod_fcgid && chown nginx:gninx /var/run/mod_fcgid

  # logs dir and logrotate config
  mkdir /var/log/btlctl && chown nginx:nginx /var/log/btlctl
  cp btlctl/redist/etc/logrotate.d/btlctl /etc/logrotate.d/

  # install init.d scripts
  cp btlctl/redist/etc/init.d/btlctl* /etc/init.d/
  
  # enable autostart
  chkconfig --add btlctl && chkconfig btlctl on
  chkconfig --add btlctl.ui && chkconfig btlctl.ui on
  ```

* copy `btlctl/redist/nginx/conf.d/baltasar_ctl_locations` to `/etc/nginx/conf.d/baltasar_ctl_locations` and include it into your nginx http {...} config section of the default server.

  Add the following location proxy_pass to `/etc/nginx/conf.d/baltasar_ctl_locations` and point it to your IP-Streams Multiview /stat page. It would look something like this:
  ```
  location /btlctl/stat {
      allow all;
      gzip off;
      add_header            Cache-Control no-cache;
      proxy_http_version    1.1;
      proxy_pass            http://nginx-rtmp.server.fqdn/mvw/stat; 
      proxy_set_header      Upgrade $http_upgrade;
      proxy_set_header      Connection $connection_upgrade;
      proxy_set_header      X-Real-IP $remote_addr;
      proxy_redirect        off;
      proxy_connect_timeout 3s;
      proxy_read_timeout    5s;
      break;
  }  
  ```

Add another location proxy_pass to `/etc/nginx/conf.d/baltasar_ctl_locations` to use IP-Streams Multiview configuration for streams mapping:
  ```
  location /btlctl/app/config.rtmp.json {
      proxy_pass            http://nginx-rtmp.server.fqdn/mvw/js/bcmeMultiStreamPlayer/config.json; 
      proxy_redirect        off;
  }  
  ```

  then restart nginx.
  ```
  service nginx restart
  ```

### Configuration

* Change VIDI Playout BalthasarLive Director configuration file at `/var/www/btlctl/btlctl.config.json`. You'll have at least change `template_engines` and `fill_engines` sections with the correct `host` and `port` values for your CasparCG servers and AMCP ports

* Change UI configuration file at `/var/www/btlctl/app/config.json`

### Start/Stop BalthasarLive Director server

* To start VIDI Playout BalthasarLive Director server:
  ```
  service btlctl start
  service btlctl.ui start
  ```
  You should be able to access BalthasarLive Director UI using WebKit-compatible browser at [http://your-server/btlctl/](http://your-server/btlctl/)

* To stop VIDI Playout BalthasarLive Director server:
  ```
  service btlctl stop
  service btlctl.ui stop
  ```
