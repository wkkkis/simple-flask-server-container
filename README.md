# ⚡ Flask Demo App — Simple Web App by Ayzak

This repository contains a **lightweight Python Flask web app**, built purely for **demonstration and educational purposes**.  
It runs locally in Docker or as a Dev Container, and can be deployed to **Azure Container Apps** using the provided infrastructure setup in `infra/`.

---

## 🧑‍💻 Local Development

The project is Dev Container–ready — you can open it instantly in **GitHub Codespaces** or **VS Code** with the **Dev Containers extension**.

### 🪄 Option 1: Run directly on your machine

1. (Optional) Create and activate a [Python virtual environment](https://docs.python.org/3/tutorial/venv.html#creating-virtual-environments):

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   python3 -m pip install -r requirements.txt
   ```

3. Start the server:

   ```bash
   python3 -m flask --debug run --port 50505
   ```

4. Open [http://127.0.0.1:50505](http://127.0.0.1:50505) in your browser.  
   Try:
   - `/` — main page
   - `/hello?name=YourName` — dynamic greeting
   - Any random path — custom 404 page

---

## 🐳 Local Development with Docker

You can also run the app inside a container — useful for consistency or testing deployment.

1. Build the image:

   ```bash
   docker build -t flask-demo .
   ```

2. Run the container:

   ```bash
   docker run -p 50505:50505 flask-demo
   ```

Then visit [http://127.0.0.1:50505](http://127.0.0.1:50505) to see it in action.

---

## ☁️ Deployment — Azure Container Apps

This project is ready to deploy to **Azure Container Apps** (with optional PostgreSQL support).  
Everything you need is pre-configured in the `infra/` directory.

### Steps to deploy

1. [Create a free Azure account](https://azure.microsoft.com/free/)  
   and make sure you have an active subscription.

2. Install the [Azure Developer CLI (azd)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).  
   _(Already included in Codespaces & VS Code Dev Containers.)_

3. Log in:

   ```bash
   azd auth login
   ```

4. Provision and deploy:

   ```bash
   azd up
   ```

   You’ll be prompted to:

   - Enter an environment name (e.g., `flaskdemo`)
   - Choose your subscription
   - Select a region (try `eastus` if unsure)

   Once finished, you’ll get a **public endpoint URL** — that’s your deployed web app 🎉

5. To deploy updates after making changes:

   ```bash
   azd deploy
   ```

---

## 💸 Costs

Azure resources in this setup use **consumption-based pricing**.  
You’ll only pay for what’s actually used — but some services (like Container Registry) have small fixed costs.

**Included resources:**

- **Azure Container App** — pay for CPU/memory time only
- **Azure Container Registry** — Basic tier
- **Azure Key Vault** — secure secrets storage
- **Log Analytics** — pay-as-you-go for monitoring

💡 Use the [Azure pricing calculator](https://azure.com/e/a0b45ff4228d46baa8ca1dbd15d62afa) to estimate your costs.

⚠️ **To avoid charges:**  
Run `azd down` or delete your resource group when you’re done.

---

## 🧠 Summary

| Feature        | Description                                   |
| -------------- | --------------------------------------------- |
| Framework      | Flask (Python 3.x)                            |
| Container      | Docker-ready                                  |
| Deployment     | Azure Container Apps                          |
| Infrastructure | Predefined in `/infra`                        |
| Environment    | Works in Codespaces or VS Code Dev Containers |

---

## 🤝 Support

If you’re experimenting with this project or using it as a learning base,  
feel free to open a **Discussion** or reach out to me on GitHub — [@wkkkis](https://github.com/wkkkis).

---

> Built by **@wkkkis** —  
> simple, scalable, and ready for the cloud. 🚀
