Deploy is a two-step process.  The build step is kept separate from the remote deployment so that the production server doesn't need to have any Go tools installed, or any other development-level dependencies.

Step 1
---

Build the binaries on a development server, and copy them to production:

```bash
./scripts/build.sh some-production-server.university.edu:/projects/sci
```

The app will be built locally and then all the deployment files will be rsynced to the destination.

Step 2
---

Get onto the production server and run the deploy:

```bash
ssh some-live-server.university.edu
cd /projects/sci
sudo ./rhel7/deploy.sh
```

Step 3
---

There is no step three.  This is a **two**-step process.