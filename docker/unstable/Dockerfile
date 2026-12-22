FROM docker.io/library/python:3.16.0a3-slim@sha256:381e4ea1a9c4be61c5b5d502a588d7392b889619c9c816ad41f8f2b28c94adbe

# This file is generated from docker:unstable in Taskfile.yml
COPY var/requirements.txt /var/tmp/build/

RUN \
    pip install -r /var/tmp/build/requirements.txt

COPY dist/*.whl /var/tmp/build/

RUN \
    pip install --no-deps /var/tmp/build/*.whl && \
    rdfpipe --version

ENTRYPOINT [ ]
