# Building the lavender kernel

The kernel tree in this repository is already merged up to:

```
4.19.325-cip137   (HEAD 98596ca1f16d, plus a small build fix commit)
```

The plan is incremental. **Do not skip a build** — flash and verify each one
before moving to the next.

```
plain  ->  bakasu (KernelSU)  ->  SUSFS  ->  NoMount
```

---

## 1. Push this tree to your own GitHub fork

1. Open <https://github.com/crdroidandroid/android_kernel_xiaomi_lavender>
   and press **Fork**. Keep the name `android_kernel_xiaomi_lavender`.
2. In the WSL clone (`~/kernel/lavender`) add your fork and push the branch:

   ```bash
   cd ~/kernel/lavender
   git remote add fork https://github.com/blazzid/android_kernel_xiaomi_lavender.git
   git push -u fork 14.0
   ```

   The history is large (several GB); the first push takes a while.
3. On the fork: **Settings -> Actions -> General -> Allow all actions**.
4. Go to the **Actions** tab. The push triggers *Build lavender (plain)*
   automatically; you can also run it from **Run workflow**.

The workflow is `.github/workflows/build-lavender-plain.yml`. It:

* installs build deps (`flex`, `bison`, `libssl-dev`, `libelf-dev`, ...),
* fetches [proton-clang](https://github.com/kdrag0n/proton-clang),
* builds `lavender_defconfig` with `LLVM=1 LLVM_IAS=1`,
* packs `Image.gz-dtb` into an AnyKernel3 zip (`lavender-plain.zip`).

Download the artifact `lavender-plain` when the job finishes.

### Flashing

* Reboot to recovery (crDroid recovery / TWRP).
* Flash `lavender-plain.zip` (it only replaces the kernel, keeps your ramdisk).
* Keep a backup of the current boot partition before flashing.

### Verify

After booting, check:

```bash
uname -r
# expected: 4.19.325-S0NiX-r1-RETRO  (or ...-cip137-...)
```

If that boots and the device is stable, the merge is good. If it does **not**
boot, capture `dmesg`/last_kmsg and stop — do not add root features yet.

---

## 2. Root / SUSFS / NoMount stages (nGKI framework)

Once the plain build boots, use the
[nGKI_Kernel_Build](https://github.com/cyberc3dr/nGKI_Kernel_Build)
(`rebase` branch) framework for the feature stages.

1. Fork `cyberc3dr/nGKI_Kernel_Build` (branch `rebase`).
2. Copy `build-notes/nGKI-workflow-lavender.yml` from this repo into the fork as
   `.github/workflows/build-lavender.yml`.
3. In that file set `KERNEL_SOURCE` to **your** kernel fork, for example:

   ```yaml
   KERNEL_SOURCE : "https://github.com/blazzid/android_kernel_xiaomi_lavender.git"
   KERNEL_BRANCH : "14.0"
   ```

4. Run the workflow once per stage, changing only the toggles:

   | Stage    | `SUSFS_ENABLE` | `NOMOUNT_ENABLE` | `KERNELSU_AUTO_GET` |
   |----------|----------------|------------------|---------------------|
   | bakasu   | `false`        | `false`          | `true` (fork=bakasu)|
   | SUSFS    | `true`         | `false`          | `true` (fork=bakasu)|
   | NoMount  | `true`         | `true`           | `true` (fork=bakasu)|

   `KERNELSU_AUTO_FORK` stays `bakasu` for all three. SUSFS is taken from the
   bundled `Patches/Patch/susfs_patch_to_4.19.patch` (v2.4.0), so
   `SUSFS_FIXED: false` and the `SUSFS_*_FIXED` fields stay empty.
   NoMount is fetched live by `patch-nomount` (currently v2.3.1).

5. Flash each artifact, boot, and verify before running the next stage.
   `BUILD_DEBUGGER: true` + `SKIP_PATCH: true` are already enabled so patch
   rejects are printed instead of aborting the whole build.

### Notes

* `KERNEL_PATCH` stays `false` (only relevant for <= 4.9).
* `NEED_DTBO: true` / `NEED_SAFE_DTBO: true` for lavender.
* The framework always appends `CONFIG_KSU=y`; that is why the plain build uses
  the self-contained workflow in this repo instead.
* If proton-clang ever fails on this tree, the fastest fallback is to use a
  different prebuilt clang by changing `CLANG_SOURCE` (nGKI) or the clone URL in
  `.github/workflows/build-lavender-plain.yml`.

---

## Local build status

This WSL machine cannot compile the kernel (no sudo for `flex`/`bison`/
`libssl-dev`, only 4 cores / 7 GB). All builds are expected to run on GitHub
Actions.
