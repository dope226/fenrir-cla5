# Fenrir CLA5 (Tecno Camon 30S) — Android 16

Port manuel de Fenrir pour Tecno Camon 30S (CLA5), Android 16 (HIOS 16).

## Appareil
- Modèle : Tecno Camon 30S (CLA5)
- SoC : MediaTek Helio G100 (MT6789)
- OS : Android 16 (HIOS 16)
- Conteneur LK : 5 partitions (lk, bl2_ext, aee, lk_main_dtb, lk_dtbo)
- Signature : CertBypass.OVERRIDE

## Patches appliqués (25)
- sec_get_vfy_policy (3 hits)
- spoof_sboot_state (6 hits)
- bypass_security_control (2 hits)
- spoof_lock_state (3 hits)
- dont_relock_seccfg (2 hits)
- avb_allow_verification_error
- force_avb_load_slot_data
- force_avb_skip_cert_vfy
- force_avb_img_auth_0
- force_img_auth_check_0
- force_avb_verity_mode_ignore_corruption
- disable_ap_watchdog (3 hits)
- enable_kernel_uart_log (3 hits)
- force_avb_public_key_trusted
- force_avb_cmdline_always
- force_get_lock_state_locked
- force_avb_tee_root_of_trust
- vol_down_fastboot
- neutralize_avb_warning_screen
- force_avb_cmdline_pubkey_digest
- force_avb_green_cmdline
- force_get_avb_boot_state
- force_set_avb_boot_state_green
- force_set_verified_boot_state_green

## Non appliqué
- disable_ap_watchdog_doe (non localisé)

## Build
cd ~/maj/fenrir
cp /chemin/vers/lk.img bin/CLA5.bin
python3 injector/inject.py CLA5 bin/CLA5.bin -o CLA5-patched-v5.bin

## Avertissements
- CLA5 n'est pas dans la liste de support officielle de Fenrir. Port manuel basé sur X6851 (MT6855) adapté au MT6789.
- force_avb_tee_root_of_trust force le retour succès sans injecter le vrai SHA-256 de la clé OEM — Play Integrity peut échouer.
- Aucun test de flash réel n'a été effectué.
- Garder un firmware stock Android 16 complet pour restauration SP Flash Tool.

## Crédits
- R0rt1z2 (Fenrir, liblk)
- Sheikh Mehraan (Fenrir-X6871-A16)
- MBuTT3178 (Fenrir-X6851B-16)
- keiwxsh (fenrir-x6851)
