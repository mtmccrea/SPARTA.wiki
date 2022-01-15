
### [14.1.22] Building n MacOS 11 Big Sur
- Cloned both SPARTA and SAF repos
- Installed Intel MKL and IPP via installer here: [installer](https://www.intel.com/content/www/us/en/developer/tools/performance-libraries.html)
  - Note only Math Kernel Library (oneMKL) and Integrated Performance Primitives (IPP) are needed
- Removed SAF repo from `/SDKs/` and replaced it with a symlink to the up-to-date version of from the (cloned/development) SAF repo directly.
  - **NOTE** I just appended `_BAK` to the linked SAF submodule then added `SDKs/Spatial_Audio_Framework_BAK/` to `.git/info/exclude`
  - the new symlinked SAF directory will show up as changed, so from the root directory of the repo you can run:
  ```
  git config submodule.SDKs/Spatial_Audio_Framework.ignore all
  ```
    - See [here](https://stackoverflow.com/questions/7912022/do-you-ignore-a-git-submodule-in-your-gitignore-or-commit-it-to-your-repo) and [here](https://git-scm.com/docs/gitmodules)
    - this can be undone by changing the `all` flag to `none`
- First installed MKL for SAF with 
```
cd scripts
sudo ./install-safmkl.sh threaded lp64
```
- This generated the requisite `/usr/local/lib/libsaf_mkl_custom_lp64.dylib` required by the default build process of SPARTA.
  - Note when SPARTA builds each plugin, the repeated warning:
  ```
  ld: warning: dylib (/usr/local/lib/libsaf_mkl_custom_lp64.dylib) was built for newer macOS version (11.0) than being linked (10.10)
  ```
- Built SPARTA (also generating an XCode project) with
  ```
  cmake -S . -B build -G Xcode -DSAF_ENABLE_SOFA_READER_MODULE=1 -DSAF_USE_INTEL_IPP=0 -DSAF_ENABLE_SIMD=1
  ```
  - Note: couldn't use `-DSAF_USE_INTEL_IPP=1` because the .dylib wasn't created by the above `install-safmkl.sh` script
    ```
    *** No rule to make target `/usr/local/lib/libsaf_ipp_custom.dylib', needed by `audio_plugins/_SPARTA_ambiDRC_/sparta_ambiDRC_artefacts/Release/VST/sparta_ambiDRC.vst/Contents/MacOS/sparta_ambiDRC'.
    ```



