# onefold
# Author: Maurizio Fonte <fonte.maurizio@gmail.com>
# Copyright (c) 2026 Maurizio Fonte
# SPDX-License-Identifier: AGPL-3.0-or-later

# ClusterFuzzLite builder: the OSS-Fuzz Go image (Go and libFuzzer), pinned
# by digest; Dependabot proposes its updates.
FROM gcr.io/oss-fuzz-base/base-builder-go:v1@sha256:d8d5d20bfaa5cab49ab4bdd652e693955f1f6ae0b66fe5ad02f4fca6072b1dc5
COPY . $SRC/onefold
WORKDIR $SRC/onefold
COPY .clusterfuzzlite/build.sh $SRC/
