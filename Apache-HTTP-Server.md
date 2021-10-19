- https://hub.docker.com/_/httpd
- https://github.com/docker-library/httpd

- https://httpd.apache.org/docs/2.4/en/

```
% docker run -it --rm httpd:2.4
Unable to find image 'httpd:2.4' locally
2.4: Pulling from library/httpd
b380bbd43752: Pull complete
d0c6942edac3: Pull complete
d027638c026c: Pull complete
17082a2122d5: Pull complete
0b7d42e498cc: Pull complete
Digest: sha256:f03a63735d3653045a3b1f5490367415e9534d8abfe0b21252454dc85ca09800
Status: Downloaded newer image for httpd:2.4
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.3. Set the 'ServerName' directive globally to suppress this message
[Tue Oct 19 13:23:40.454836 2021] [mpm_event:notice] [pid 1:tid 140528557585536] AH00489: Apache/2.4.51 (Unix) configured -- resuming normal operations
[Tue Oct 19 13:23:40.454978 2021] [core:notice] [pid 1:tid 140528557585536] AH00094: Command line: 'httpd -D FOREGROUND'


 % docker container ls
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                               NAMES
9621308e750c   httpd:2.4      "httpd-foreground"       57 seconds ago   Up 56 seconds   80/tcp                              relaxed_swartz


% docker exec -ti 9621308e750c sh
# ls
bin  build  cgi-bin  conf  error  htdocs  icons  include  logs	modules

# pwd
/usr/local/apache2

# cd conf
# ls
extra  httpd.conf  magic  mime.types  original

# exit


% mkdir apache
% docker cp 9621308e750c:/usr/local/apache2/conf ./apache
```