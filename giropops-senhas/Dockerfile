FROM cgr.dev/chainguard/python:latest-dev@sha256:4ce2a816a359b0fd231a23361edaa15284143d2209bfc3e85ea4fca8a4dfc8d5 as builder

WORKDIR /giropops-senhas

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --user

FROM cgr.dev/chainguard/python:latest@sha256:132d5a4bcae283946e429b5f727acd8e13188c56d8cc0dc86a9c4e4c7be50797

WORKDIR /giropops-senhas

COPY --from=builder /home/nonroot/.local/lib/python3.12/site-packages /home/nonroot/.local/lib/python3.12/site-packages

COPY src/app.py src/tailwind.config.js ./
COPY src/static ./static
COPY src/templates ./templates

ENTRYPOINT [ "python", "-m" , "flask", "run", "--host=0.0.0.0" ]
