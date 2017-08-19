Welcome to the ohie-zh wiki!


# https://hub.docker.com/r/brandonstevens/mirth-connect/
FROM java
#FROM  registry.cn-hangzhou.aliyuncs.com/luckynum7/java
ENV MIRTH_CONNECT_VERSION 3.5.0.8232.b2153


# Mirth Connect is run with user `connect`, uid = 1000
# If you bind mount a volume from the host or a data container,
# ensure you use the same uid
RUN useradd -u 1000 mirth


COPY sources.list /etc/apt/


#RUN  java -version
# grab gosu for easy step-down from root
RUN gpg --keyserver pool.sks-keyservers.net --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4

#RUN  apt-get update && apt-get install gnupg
#RUN apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4



RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates wget && rm -rf /var/lib/apt/lists/* \
	&& wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/1.2/gosu-$(dpkg --print-architecture)" \
	&& wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/1.2/gosu-$(dpkg --print-architecture).asc" \
	&& gpg --verify /usr/local/bin/gosu.asc \
	&& rm /usr/local/bin/gosu.asc \
	&& chmod +x /usr/local/bin/gosu

VOLUME /opt/mirth-connect/appdata

RUN \
  cd /tmp && \
  wget http://downloads.mirthcorp.com/connect/$MIRTH_CONNECT_VERSION/mirthconnect-$MIRTH_CONNECT_VERSION-unix.tar.gz && \
  tar xvzf mirthconnect-$MIRTH_CONNECT_VERSION-unix.tar.gz && \
  rm -f mirthconnect-$MIRTH_CONNECT_VERSION-unix.tar.gz && \
  mv Mirth\ Connect/* /opt/mirth-connect/ && \
  chown -R mirth /opt/mirth-connect

WORKDIR /opt/mirth-connect

# set spool volume for messages exchange with Docker host ----
RUN mkdir /var/spool/mirth
RUN chown -R mirth /var/spool/mirth
VOLUME /var/spool/mirth
# ----

EXPOSE 8080 8443

COPY docker-entrypoint.sh /
ENTRYPOINT ["/docker-entrypoint.sh"]

CMD ["java", "-jar", "mirth-server-launcher.jar"]




deb http://mirrors.ustc.edu.cn/debian jessie main
# deb-src http://mirrors.ustc.edu.cn/debian stable main contrib non-free
deb http://mirrors.ustc.edu.cn/debian jessie-updates main
#deb http://mirrors.ustc.edu.cn jessie main
#deb http://mirrors.ustc.edu.cn jessie-updates main
#deb http://mirrors.ustc.edu.cn jessie/updates main
deb http://mirrors.ustc.edu.cn/debian-security/ jessie/updates main
