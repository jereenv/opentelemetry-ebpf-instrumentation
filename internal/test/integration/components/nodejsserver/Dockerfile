FROM node:24-slim@sha256:2c87ef9bd3c6a3bd4b472b4bec2ce9d16354b0c574f736c476489d09f560a203

# Set the working directory to /build
WORKDIR /

# Copy the source code into the image for building
COPY internal/test/integration/components/nodejsserver .

# Install dependencies from committed lockfile
RUN npm ci

EXPOSE 3030
EXPOSE 3033

# Run the node app
CMD [ "node", "app" ]
