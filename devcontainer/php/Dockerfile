### Base image ###
FROM ubuntu:26.04

ARG APACHE_DOCROOT="/var/www/html"
ARG USER="webdev"
ARG USER_GROUP="webdev"
ARG PHP_VERSION="8.4"

# Environment
ENV HOME=/home/${USER}
ENV USER=${USER}
ENV USER_GROUP=${USER_GROUP}
ENV PHP_VERSION=${PHP_VERSION}

RUN rm -rf /var/lib/apt/lists/*

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        apt-transport-https \
        bash-completion \
        build-essential \
        ca-certificates \
        clang \
        curl \
        emacs-nox \
        gnupg \
        jq \
        less \
        locales \
        lsof \
        man-db \
        multitail \
        nano \
        ninja-build \
        ripgrep \
        rlwrap \
        rsync \
        ssl-cert \
        sudo \
        stow \
        time \
        unzip \
        vim \
        w3m \
        wget \
        zip \
    && locale-gen en_US.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

COPY install-packages upgrade-packages /usr/bin/
RUN chmod +x /usr/bin/install-packages /usr/bin/upgrade-packages

# Create the group + user (remove default ubuntu user with UID 1000 if present)
RUN (id -u ubuntu >/dev/null 2>&1 && userdel -r ubuntu || true) \
    && useradd -l -G sudo -md /home/${USER} -s /bin/bash -p ${USER} ${USER} \
    && sed -i.bkp -e '/Defaults\tuse_pty/d' -e 's/%sudo\s\+ALL=(ALL\(:ALL\)\?)\s\+ALL/%sudo ALL=NOPASSWD:ALL/g' /etc/sudoers \
    && sudo echo "Running 'sudo' for user: success" \
    && mkdir -p /home/${USER}/.bashrc.d \
    && echo -e "\nfor i in \$(ls -A \$HOME/.bashrc.d/); do source \$HOME/.bashrc.d/\$i; done\n" >> /home/${USER}/.bashrc \
    && mkdir -p /home/${USER}/.local/share/bash-completion/completions

# Add packages.sury.org PHP repository and install PHP + Apache2
RUN curl -sSLo /tmp/debsuryorg-archive-keyring.deb https://packages.sury.org/debsuryorg-archive-keyring.deb \
    && dpkg -i /tmp/debsuryorg-archive-keyring.deb \
    && rm -f /tmp/debsuryorg-archive-keyring.deb \
    && . /etc/os-release \
    && printf "Types: deb\nURIs: https://packages.sury.org/php/\nSuites: %s\nComponents: main\nSigned-By: /usr/share/keyrings/debsuryorg-archive-keyring.gpg\n" "${UBUNTU_CODENAME:-$VERSION_CODENAME}" > /etc/apt/sources.list.d/php.sources \
    && install-packages \
        apache2 \
        php${PHP_VERSION} \
        php${PHP_VERSION}-amqp \
        php${PHP_VERSION}-apcu \
        php${PHP_VERSION}-bcmath \
        php${PHP_VERSION}-bz2 \
        php${PHP_VERSION}-cli \
        php${PHP_VERSION}-common \
        php${PHP_VERSION}-curl \
        php${PHP_VERSION}-dev \
        php${PHP_VERSION}-fpm \
        php${PHP_VERSION}-gd \
        php${PHP_VERSION}-gmp \
        php${PHP_VERSION}-imagick \
        php${PHP_VERSION}-intl \
        php${PHP_VERSION}-mbstring \
        php${PHP_VERSION}-mysql \
        php${PHP_VERSION}-opcache \
        php${PHP_VERSION}-pgsql \
        php${PHP_VERSION}-readline \
        php${PHP_VERSION}-redis \
        php${PHP_VERSION}-soap \
        php${PHP_VERSION}-sqlite3 \
        php${PHP_VERSION}-xdebug \
        php${PHP_VERSION}-xml \
        php${PHP_VERSION}-xsl \
        php${PHP_VERSION}-zip \
    && update-alternatives --set php /usr/bin/php${PHP_VERSION} \
    && ln -sf /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load \
    && mkdir -p /var/run/apache2 /var/lock/apache2 \
    && chown -R ${USER}:${USER_GROUP} /etc/apache2 /var/run/apache2 /var/lock/apache2 /var/log/apache2 /var/www/html \
    && rm -rf /var/lib/apt/lists/*

COPY apache2/httpd.conf /etc/apache2/apache2.conf
COPY apache2/envvars /etc/apache2/envvars

# Enable apache modules
RUN a2enmod headers rewrite proxy proxy_fcgi proxy_http ssl

# Save bash history
RUN SNIPPET="export PROMPT_COMMAND='history -a' && export HISTFILE=/commandhistory/.bash_history" \
    && mkdir /commandhistory \
    && touch /commandhistory/.bash_history \
    && chown -R $USER /commandhistory \
    && echo "$SNIPPET" >> "/home/$USER/.bashrc"

# Expose port 8080
EXPOSE 8080

USER ${USER}