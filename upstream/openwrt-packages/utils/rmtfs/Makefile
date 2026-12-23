# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=rmtfs
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/linux-msm/rmtfs.git
PKG_SOURCE_VERSION:=586372e575f5cc1a7cbb170219ab6df98f394cae
# shortcut: pin exact mirror hash from CI dl/ before openwrt/packages PR
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Miguel Fuertes <hkfuertes@gmail.com>

PKG_BUILD_PARALLEL:=1
PKG_BUILD_DEPENDS:=libqrtr libudev-zero

include $(INCLUDE_DIR)/package.mk

TARGET_LDFLAGS += -lqrtr -ludev -lpthread

MAKE_FLAGS += \
	CC="$(TARGET_CC)" \
	CFLAGS="$(TARGET_CFLAGS)" \
	LDFLAGS="$(TARGET_LDFLAGS)"

define Package/rmtfs
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Qualcomm Remote Filesystem service daemon
  DEPENDS:=+libqrtr +libudev-zero
endef

define Package/rmtfs/description
  Qualcomm Remote Filesystem (rmtfs) daemon that serves EFS/NV storage
  partitions to the remote modem processor over QRTR.
endef

define Build/Compile
	$(call Build/Compile/Default,rmtfs)
endef

define Package/rmtfs/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/rmtfs $(1)/usr/sbin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/rmtfs.init $(1)/etc/init.d/rmtfs
endef

$(eval $(call BuildPackage,rmtfs))
