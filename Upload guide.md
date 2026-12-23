# RideRescue: upload only 3 files (no token needed)

Pushpa, forget the token and the secure page. I packed the whole
RideRescue server into **3 small files**. I tested them: the app
starts, the home page opens, and OTP login works.

The 3 files are:

1. `main.py`
2. `requirements.txt`
3. `render.yaml`

## Step 1 — Save the 3 files on your iPhone

Open each file I sent and save it to the **Files** app.

## Step 2 — Upload them to GitHub

1. Open your repository: **github.com/dharsinik2110-hue/riderescue**
2. Tap **Add file** → **Upload files**
   (on the empty-repository page, the link says
   "uploading an existing file")
3. Choose the 3 files from Files.
4. Tap **Commit changes**.

## Step 3 — Delete the token

Because a token was pasted in chat, please delete it so nobody can
use it: GitHub → Settings → Developer settings →
Personal access tokens → **riderescue-upload** → Delete.
We do not need it anymore.

## Step 4 — Tell me "uploaded"

I will check the repository, then guide you to connect Render
(New → Blueprint → riderescue). Render will ask for your phone
number for ADMIN_PHONE. After it deploys, you open the link in
Safari → Share → Add to Home Screen, and RideRescue is on your
iPhone.

Note: your repository is still public. The 3 files contain no
passwords, but please make it private when you can:
repository → Settings → Danger Zone → Change visibility →
Make private.
