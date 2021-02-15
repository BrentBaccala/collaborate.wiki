    Script for installing a BigBlueButton 2.2 (or later) server in under 30 minutes.

    This script also supports installation of a coturn (TURN) server on a separate server.

    USAGE:
        wget -qO- https://ubuntu.bigbluebutton.org/bbb-install.sh | bash -s -- [OPTIONS]

    OPTIONS (install BigBlueButton):

      -v <version>           Install given version of BigBlueButton (e.g. 'xenial-22') (required)

      -s <hostname>          Configure server with <hostname>
      -e <email>             Email for Let's Encrypt certbot

      -x                     Use Let's Encrypt certbot with manual dns challenges

      -a                     Install BBB API demos
      -g                     Install Greenlight
      -c <hostname>:<secret> Configure with coturn server at <hostname> using <secret>

      -m <link_path>         Create a Symbolic link from /var/bigbluebutton to <link_path> 

      -p <host>              Use apt-get proxy at <host>
      -r <host>              Use alternative apt repository (such as https://packages-eu.bigbluebutton.org)

      -d                     Skip SSL certificates request (use provided certificates from mounted volume)
      -w                     Install UFW firewall (recommended)

      -X                     Debugging (set bash -x flag to print each command as its executed)
      -h                     Print help

    OPTIONS (install coturn only):

      -c <hostname>:<secret> Setup a coturn server with <hostname> and <secret> (required)
      -e <email>             Configure email for Let's Encrypt certbot (required)

    OPTIONS (install Let's Encrypt certificate only):

      -s <hostname>          Configure server with <hostname> (required)
      -e <email>             Configure email for Let's Encrypt certbot (required)
      -l                     Only install Let's Encrypt certificate (not BigBlueButton)
      -x                     Use Let's Encrypt certbot with manual dns challenges (optional)


    EXAMPLES:

    Sample options for setup a BigBlueButton server

        -v xenial-22
        -v xenial-22 -s bbb.example.com -e info@example.com
        -v xenial-22 -s bbb.example.com -e info@example.com -g
        -v xenial-22 -s bbb.example.com -e info@example.com -g -c turn.example.com:1234324

    Sample options for setup of a coturn server (on a different server)

        -c turn.example.com:1234324 -e info@example.com

    SUPPORT:
        Community: https://bigbluebutton.org/support
             Docs: https://github.com/bigbluebutton/bbb-install
