# Qualcomm SM8250 display HAL for Lenovo TB-J716F

Display HAL fork used by the Lenovo TB-J716F (`p11_pro_plus`) crDroid 17 port.

Build status: the full crDroid 17 build completes with this tree; runtime has not been manually tested on the device.

## Origin and attribution

- Original vendor source: Qualcomm CodeAurora `https://git.codelinaro.org/clo/la/platform/hardware/qcom/display`, recorded in `.gitupstream`
- LineageOS integration source: `https://github.com/LineageOS/android_hardware_qcom_display`, branch `lineage-24.0-caf-sm8250`
- Android 16/17 compatibility work: `wanfanggreat` at `https://github.com/wanfanggreat/android_hardware_qcom_display`, including the `HWLayersInfo` ABI compatibility tail and the missing-LTM XML fallback
- Current fork: `https://github.com/johannesbrauer/android_hardware_qcom_display`, branch `17.0`

This fork retains the upstream git history, including commits and authorship from Qualcomm CodeAurora, LineageOS, and other contributors. Do not squash, rewrite, or remove upstream author and copyright information when updating it.

## License

Each source file retains its copyright and license header. Files derived from Qualcomm CodeAurora carry the BSD 3-clause style license reproduced in their headers. `libcopybit` is under Apache-2.0; see `libcopybit/NOTICE`. Check the applicable file header before redistributing a file or binary.
