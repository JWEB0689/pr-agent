# Use an official Python runtime as a parent image
FROM python:3.11-slim

# Install uv
COPY --from=ghcr.io/astral-sh/uv:0.13.8@sha256:5cc1805e2426484abca4ad46ea783bab281fdb225fd82d8ce6d66a81254bac85 /uv /uvx /bin/

# Set the working directory in the container
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in pyproject.toml
RUN uv pip install --system .[cli]

# Run entrypoint.sh when the container launches
ENTRYPOINT ["python3", "-m", "pr_agent.main"]
