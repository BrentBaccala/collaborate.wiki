    Script for installing a BigBlueButton 3.0 server in under 30 minutes.

    USAGE:
        wget -qO- https://raw.githubusercontent.com/bigbluebutton/bbb-install/v3.0.x-release/bbb-install.sh | bash -s -- [OPTIONS]

    OPTIONS (install BigBlueButton):

      -v <version>           Install given version of BigBlueButton (e.g. 'jammy-300') (required)

      -s <hostname>          Configure server with <hostname>
      -e <email>             Email for Let's Encrypt certbot

      -x                     Use Let's Encrypt certbot with manual DNS challenges

      -g                     Install Greenlight version 3
      -k                     Install Keycloak version 20

      -t <key>:<secret>      Install BigBlueButton LTI framework tools and add/update LTI consumer credentials <key>:<secret>

      -c <hostname>:<secret> Configure with external coturn server at <hostname> using <secret> (instead of built-in TURN server)

      -m <link_path>         Create a Symbolic link from /var/bigbluebutton to <link_path>

      -p <host>[:<port>]     Use apt-get proxy at <host> (default port 3142)
      -r <host>              Use alternative apt repository (such as packages-eu.bigbluebutton.org)

      -d                     Skip SSL certificates request (use provided certificates from mounted volume) in /local/certs/
      -w                     Install UFW firewall (recommended)

      -j                     Allows the installation of BigBlueButton to proceed even if not all requirements [for production use] are met.
      -i                     Allows the installation of BigBlueButton to proceed even if Apache webserver is installed.

      -h                     Print help

    OPTIONS (install Let's Encrypt certificate only):

      -s <hostname>          Configure server with <hostname> (required)
      -e <email>             Configure email for Let's Encrypt certbot (required)
      -l                     Only install Let's Encrypt certificate (not BigBlueButton)
      -x                     Use Let's Encrypt certbot with manual dns challenges (optional)

    OPTIONS (install Greenlight only):

      -g                     Install Greenlight version 3 (required)
      -k                     Install Keycloak version 20 (optional)


    EXAMPLES:

    Sample options for setup a BigBlueButton server

        -v jammy-300
        -v jammy-300 -s bbb.example.com -e info@example.com
        -v jammy-300 -s bbb.example.com -e info@example.com -g

    SUPPORT:
        Community: https://bigbluebutton.org/support
             Docs: https://github.com/bigbluebutton/bbb-install
