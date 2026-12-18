FROM cgr.dev/chainguard/python:latest-dev@sha256:7987572490c3fd25cff98c4eb1ed5b5c55ff242a903317b46457f819fff3907c as builder

WORKDIR /giropops-senhas

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --user

FROM cgr.dev/chainguard/python:latest@sha256:13cbd50081a43ebafdd75a287f6a05de939b11dc2bd21f1ecfbe269d58fb8776

WORKDIR /giropops-senhas

COPY --from=builder /home/nonroot/.local/lib/python3.12/site-packages /home/nonroot/.local/lib/python3.12/site-packages

COPY src/app.py src/tailwind.config.js ./
COPY src/static ./static
COPY src/templates ./templates

ENTRYPOINT [ "python", "-m" , "flask", "run", "--host=0.0.0.0" ]
