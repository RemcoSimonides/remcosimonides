## SSH into NAS and Run `git pull` to Publish Website

1. **Open Terminal** on your local machine.

2. **SSH into your NAS:**
  ```sh
  ssh username@nas-ip-address
  ```

3. **Navigate to your website directory:**
  ```sh
  cd /path/to/website
  ```

4. **Run `git pull` to update the site:**
  ```sh
  git pull
  ```

5. **Verify the update** and restart any necessary services if required.

---

**Example:**
```sh
ssh admin@192.168.1.100
cd /volume1/web/mywebsite
git pull
```