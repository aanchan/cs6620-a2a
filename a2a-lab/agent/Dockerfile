# The A2A project's Hello World sample agent, pinned to a tested commit.
FROM python:3.12-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends git \
 && rm -rf /var/lib/apt/lists/*

ARG SAMPLES_COMMIT=81e5f1bec7f6e47ff3e48ad4c3d405479337e002
RUN git clone https://github.com/a2aproject/a2a-samples.git /src \
 && cd /src && git checkout "$SAMPLES_COMMIT"

WORKDIR /src/samples/python/agents/helloworld
RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 9999
CMD ["python", "."]
