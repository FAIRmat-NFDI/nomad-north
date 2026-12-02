# https://hub.jupyter.org/helm-chart/
# https://github.com/jupyterhub/zero-to-jupyterhub-k8s/blob/main/images/hub/Dockerfile

ARG Z2JH_VERSION=4.4.5 \
    NB_USER=jovyan \
    NB_UID=1000

FROM quay.io/jupyterhub/k8s-hub:$Z2JH_VERSION

USER root

RUN pip install --no-cache-dir \
   jinjaMarkdown

USER ${NB_USER}:

COPY logo /usr/local/share/north/logo
COPY templates /usr/local/share/north/templates
COPY jupyterhub_config_k8s.py /usr/local/etc/jupyterhub/jupyterhub_config.d/north.py