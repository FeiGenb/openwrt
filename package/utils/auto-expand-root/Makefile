include $(TOPDIR)/rules.mk

PKG_NAME:=auto-expand-root
PKG_VERSION:=1.1.0
PKG_RELEASE:=1

PKG_MAINTAINER:=FeiGenb <125167498+FeiGenb@users.noreply.github.com>
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/auto-expand-root
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Automatically expand root partition/filesystem on first boot (ext4 & squashfs)
  DEPENDS:=+parted +losetup +resize2fs +blkid +e2fsprogs +f2fs-tools +ubus +jsonfilter
endef

define Package/auto-expand-root/description
  This package automatically expands the root partition (ext4 or squashfs) to
  fill all available space on first boot. The required expand-root.sh is
  bundled in this package (no network access needed at build or run time).
endef

define Build/Compile
endef

define Package/auto-expand-root/install
	# [意图] expand-root.sh 内置进插件（原为构建时 wget 自 openwrt.org，
	# 该 wiki 现被 Anubis 反爬拦截且 _export 端点已不可用，构建时下载会拿到错误页）
	$(INSTALL_DIR) $(1)/root
	$(INSTALL_DATA) ./files/expand-root.sh $(1)/root/expand-root.sh

	# [意图] 首次启动初始化脚本；完成扩容后自行返回 0，让 uci-defaults 自动移除
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/auto-expand-root.init $(1)/etc/uci-defaults/99-auto-expand-root
endef

$(eval $(call BuildPackage,auto-expand-root))
