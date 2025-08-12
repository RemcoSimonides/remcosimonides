## SSH into NAS and Run `git pull` to Publish Website

1. **Open Terminal** on your local machine.

2. **SSH into your NAS:**
  ```sh
  ssh username@nas-ip-address
  sudo bash
  cd /volume1/docker/sites/remcosimonides
  docker run --rm -v "/volume1/docker/sites/remcosimonides":/app -w /app alpine/git pull
  ```

3. **Verify the update** and restart any necessary services if required.

---

**Example:**
```sh
ssh admin@192.168.1.100
cd /volume1/web/mywebsite
git pull
```