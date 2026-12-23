include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/image.mk

# [意图] OpenWrt 主分支的 include/image-commands.mk 没有 Build/gzip，但 XG2010G 的镜像定义使用
# `kernel-bin | gzip`；仅在 airoha target 内补回，避免修改顶层文件。
# [Intent] Top-level image-commands.mk has no Build/gzip, while XG2010G images use it.
define Build/gzip
	$(STAGING_DIR_HOST)/bin/gzip -f -9n -c $@ $(1) > $@.new
	@mv $@.new $@
endef

loadaddr-$(CONFIG_TARGET_airoha_an7581) := 0x80200000
loadaddr-$(CONFIG_TARGET_airoha_an7583) := 0x80200000
loadaddr-$(CONFIG_TARGET_airoha_an7589) := 0x80200000
loadaddr-$(CONFIG_TARGET_airoha_en7523) := 0x80200000

# default all platform image(fit) build
define Device/Default
  PROFILES = Default $$(DEVICE_NAME)
  KERNEL_NAME := Image
  KERNEL = kernel-bin | lzma | \
	fit lzma $$(KDIR)/image-$$(firstword $$(DEVICE_DTS)).dtb
  KERNEL_INITRAMFS = kernel-bin | lzma | \
	fit lzma $$(KDIR)/image-$$(firstword $$(DEVICE_DTS)).dtb
  KERNEL_LOADADDR = $(loadaddr-y)
  FILESYSTEMS := squashfs
  DEVICE_DTS = $$(SOC)-$(lastword $(subst _, ,$(1)))
  DEVICE_DTS_DIR := ../dts
  IMAGES := sysupgrade.bin
  IMAGE/sysupgrade.bin := append-kernel | pad-to 128k | append-rootfs | \
	pad-rootfs | append-metadata
endef

include $(SUBTARGET).mk

define Image/Build
	$(call Image/Build/$(1),$(1))
endef

$(eval $(call BuildImage))
