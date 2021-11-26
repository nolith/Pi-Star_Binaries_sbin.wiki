# Howto run M17 on a pi-star

**Beware this is highly experimental and may break your pi-star**

Review the changes compare d to a regular pi-star:

- [/usr/local/sbin changes](https://github.com/AndyTaylorTweet/Pi-Star_Binaries_sbin/compare/master...nolith:M17)
- [/usr/local/bin changes](https://github.com/AndyTaylorTweet/Pi-Star_v4_Binaries_bin/compare/master...nolith:M17)
- [dashboard changes](https://github.com/AndyTaylorTweet/Pi-Star_DV_Dash/compare/master...nolith:M17)


SSH into your pi-star and run:

```bash
curl https://raw.githubusercontent.com/nolith/Pi-Star_Binaries_sbin/M17/pistar-install-m17 | sudo bash -
```

You can review the installation script [here](https://github.com/nolith/Pi-Star_Binaries_sbin/blob/M17/pistar-install-m17).


### Uninstall

You can remove the changes made by this script running

```bash
sudo pistar-uninstall-m17
```

