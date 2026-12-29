# What `spin test` and `sh oracle/run.sh` need: Spinel, redis-server and
# redis-rb, the gem the oracle compares against.
FROM redis:7.4.8 AS redis

FROM ruby:3.4.11-trixie

# The commit Roundhouse builds with (.github/spinel-revision there).
ARG SPINEL_PIN=d51d9c8d51f98849e32a895c0d405fa5b460d863

RUN apt-get update -qq \
 && apt-get install -y -qq --no-install-recommends \
      build-essential pkg-config libssl-dev ca-certificates curl \
      git gh sudo openssh-client less procps jq ripgrep \
 && rm -rf /var/lib/apt/lists/*

COPY --from=redis /usr/local/bin/redis-server /usr/local/bin/redis-cli /usr/local/bin/
RUN redis-server --version && redis-cli --version

# Outside the checkout: spin compiles every source file under the package
# root, Spinel's own included.
RUN git clone --quiet https://github.com/matz/spinel /tmp/spinel \
 && git -C /tmp/spinel checkout --quiet "$SPINEL_PIN" \
 && make -C /tmp/spinel deps \
 && make -C /tmp/spinel -j4 all \
 && make -C /tmp/spinel install PREFIX=/usr/local \
 && rm -rf /tmp/spinel \
 && spinel --version

RUN gem install --no-document redis -v '~> 5.4'

RUN useradd -m -s /bin/bash -u 1000 dev \
 && echo 'dev ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/dev
USER dev
