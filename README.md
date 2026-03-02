# Torque Agent Setup

## Step 1: Get Docker and kubectl

You need two things first:

1. **Docker** – [Download it here](https://docs.docker.com/desktop/install/mac-install/), install, and make sure it's running (you'll see the whale icon in your menu bar).

2. **kubectl** – Run this in your terminal:
   ```bash
   brew install kubectl
   ```

That's it. Torque could add this to their install screen so people know what they need before they start.

### 1b. Change namespace and service to default

Pretty easy – we just switched the namespace and service to `default`.
