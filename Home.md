Welcome to the etc-document wiki!

### jenkins 설치(with yum)
<pre><code
>[user]$ sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
[user]$ sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key</code></pre>

### config
<pre><code
>[user]$ sudo vi /etc/sysconfig/jenkins
...
## Type:        integer(0:65535)
## Default:     8080
## ServiceRestart: jenkins
#
# Port Jenkins is listening on.
# Set to -1 to disable
#
JENKINS_PORT="9090"

## Type:        string
## Default:     ""
## ServiceRestart: jenkins
#
# IP address Jenkins listens on for HTTP requests.
# Default is all interfaces (0.0.0.0).
#
JENKINS_LISTEN_ADDRESS="0.0.0.0"
...</code></pre>
