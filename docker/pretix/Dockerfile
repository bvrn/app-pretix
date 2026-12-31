FROM pretix/standalone:2026.10.2

USER root

ENV IMAGE_CRON_DIR="/image/cron" \
    IMAGE_CONFIG_DIR="/image/config"

ADD files /image
COPY crontab /tmp/crontab

RUN mv /image/supervisord/crond.conf /etc/supervisord/crond.conf && \
    pip install crontab && chmod 644 $IMAGE_CONFIG_DIR/ssl/*.crt && chmod +x $IMAGE_CRON_DIR/cron.py

RUN pip3 install pretix-sepadebit pretix-passbook

USER pretixuser

RUN cd /pretix/src && make production

ENTRYPOINT ["pretix"]
CMD ["all"]
