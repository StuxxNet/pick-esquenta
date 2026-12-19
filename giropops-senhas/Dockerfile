FROM cgr.dev/chainguard/python:latest-dev@sha256:456e102a3d93ca410cc96fb697cb2f12e608a3cfe94daafb53006ef7bfc3958a as builder

WORKDIR /giropops-senhas

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --user

FROM cgr.dev/chainguard/python:latest@sha256:239da264373ca54bfbb56de061222d39bc67a5f4880fba71f3dac6da970b2dc0

WORKDIR /giropops-senhas

COPY --from=builder /home/nonroot/.local/lib/python3.12/site-packages /home/nonroot/.local/lib/python3.12/site-packages

COPY src/app.py src/tailwind.config.js ./
COPY src/static ./static
COPY src/templates ./templates

ENTRYPOINT [ "python", "-m" , "flask", "run", "--host=0.0.0.0" ]
