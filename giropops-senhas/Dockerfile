FROM cgr.dev/chainguard/python:latest-dev@sha256:ddadf277d6c6b976870f996a390e1fc912e3a7f685d83a75182f42a739027f89 as builder

WORKDIR /giropops-senhas

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --user

FROM cgr.dev/chainguard/python:latest@sha256:07df561794ce9b796f55ec89c29de77550fdf758c666790822d8dd7485aa70f3

WORKDIR /giropops-senhas

COPY --from=builder /home/nonroot/.local/lib/python3.12/site-packages /home/nonroot/.local/lib/python3.12/site-packages

COPY src/app.py src/tailwind.config.js ./
COPY src/static ./static
COPY src/templates ./templates

ENTRYPOINT [ "python", "-m" , "flask", "run", "--host=0.0.0.0" ]
