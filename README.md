# icegood/hostap

Mirror of [w1.fi hostap](https://git.w1.fi/cgit/hostap/) (hostapd / wpa_supplicant) plus
OpenWrt-based branches.

- `main`, `2_12`, `pending` and the `hostap_*` tags are synced from upstream daily by
  `.github/workflows/sync-upstream.yml` (on this `sync` branch, the default branch). Run it by
  hand under Actions → "Sync from w1.fi hostap" → Run workflow.
- `openwrt_<release>_based` branches: the hostap commit the OpenWrt release pins, OpenWrt's
  `package/network/services/hostapd/patches/*` and `src/` overlay as commits, then own changes.
  The OpenWrt build pins `PKG_SOURCE_VERSION` from `openwrt_25.12.6_based`.
