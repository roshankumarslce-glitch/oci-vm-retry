# Oracle Always Free VM Auto-Retry — Simple Setup

> **Safety:** Private key kabhi repo file me ya chat me mat daalna! Sirf **GitHub → Settings → Secrets and variables → Actions** me save karna.

## Required GitHub Secrets (8 total)

| Secret Name | Kahan milega? |
|---|---|
| `OCI_REGION` | e.g. `ap-mumbai-1` (Oracle Config preview) |
| `OCI_USER_ID` | Oracle Profile → User OCID |
| `OCI_TENANCY_ID` | Oracle Tenancy OCID |
| `OCI_KEY_FINGERPRINT` | Oracle Profile → API Keys → Fingerprint |
| `OCI_PRIVATE_KEY` | Downloaded `.pem` file ka poora text |
| `OCI_SUBNET_ID` | Networking → VCN → Public Subnet OCID |
| `OCI_IMAGE_ID` | Compute → Images → Ubuntu 24.04 ARM (`aarch64`) OCID |
| `OCI_SSH_PUBLIC_KEY` | `ssh-ed25519 ...` single-line public key |

## Optional Secrets
- `OCI_OCPUS` — default `2` *(Always Free ₹0)*
- `OCI_MEMORY_IN_GBS` — default `12` *(Always Free ₹0)*
- `OCI_SHAPE` — default `VM.Standard.A1.Flex`
- `OCI_AVAILABILITY_DOMAIN` — blank chhod do (auto try karega)
- `TELEGRAM_BOT_API_KEY` + `TELEGRAM_USER_ID` — VM milte hi Telegram alert!

## Run Kaise Karein?
1. Repo → **Actions** tab → **`Auto-Retry Oracle Always Free VM`**
2. **Run workflow** dabao (pehle test ke liye)
3. Uske baad ye **har 15 minute** automatically retry karega — aur 1 VM ban jaate hi duplicate VM nahi banayega (`OCI_MAX_INSTANCES=1`)!
