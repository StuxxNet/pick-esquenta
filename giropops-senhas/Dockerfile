FROM cgr.dev/chainguard/python:latest-dev@sha256:0461311b06035fef2d92e12f8464bb7350f58ce0b733659b76978b4775e3ca8a as builder

WORKDIR /giropops-senhas

COPY src/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt --user

FROM cgr.dev/chainguard/python:latest@sha256:d8ff1d44bbfbff05a16cddf89034db28b13ad4a53ff9064b131f543970adec96

WORKDIR /giropops-senhas

COPY --from=builder /home/nonroot/.local/lib/python3.12/site-packages /home/nonroot/.local/lib/python3.12/site-packages

COPY src/app.py src/tailwind.config.js ./
COPY src/static ./static
COPY src/templates ./templates

ENTRYPOINT [ "python", "-m" , "flask", "run", "--host=0.0.0.0" ]
