include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-xboxdownload-openwrt
XBOXDOWNLOAD_ROOT:=$(realpath $(CURDIR))/../..
XBOXDOWNLOAD_VERSION:=$(strip $(shell cat $(XBOXDOWNLOAD_ROOT)/package/VERSION))
PKG_VERSION:=$(word 1,$(subst -r, ,$(XBOXDOWNLOAD_VERSION)))
PKG_RELEASE:=$(word 2,$(subst -r, ,$(XBOXDOWNLOAD_VERSION)))
PKG_FILE_DEPENDS:=$(XBOXDOWNLOAD_ROOT)/package $(XBOXDOWNLOAD_ROOT)/docs/assets/logo.svg
PKG_LICENSE:=AGPL-3.0-only
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=3. Applications
  TITLE:=Xbox Download Helper
  URL:=https://github.com/Zachery-Liu/luci-app-xboxdownload-openwrt
  PKGARCH:=all
  DEPENDS:=+luci-base +dnsmasq-full +uhttpd +firewall4 +curl +ca-bundle +uclient-fetch +flock +openssl-util
endef

define Package/$(PKG_NAME)/description
  Per-device Xbox download CDN selection and HTTP redirects.
endef

define Build/Compile
endef

SERVICE:=xboxdownload_openwrt
DATA:=usr/share/$(SERVICE)
ASSETS:=$(SERVICE)_$(subst .,_,$(PKG_VERSION))_$(PKG_RELEASE)
XBOXDOWNLOAD_MENU:=usr/share/luci/menu.d/luci-app-$(SERVICE).json

define Package/$(PKG_NAME)/install
	$(CP) $(XBOXDOWNLOAD_ROOT)/package/root/. $(1)/
	chmod 0755 $(1)/etc/init.d/$(SERVICE) $(1)/usr/libexec/rpcd/$(SERVICE) \
		$(1)/$(DATA)/http/cgi-bin/redirect $(1)/$(DATA)/supervise
	$(INSTALL_DIR) $(1)/lib/upgrade/keep.d
	printf '%s\n' /etc/config/$(SERVICE) /etc/$(SERVICE)/ > $(1)/lib/upgrade/keep.d/$(PKG_NAME)
	$(INSTALL_BIN) $(XBOXDOWNLOAD_ROOT)/package/post-install $(1)/$(DATA)/post-install
	$(INSTALL_BIN) $(XBOXDOWNLOAD_ROOT)/package/pre-deinstall $(1)/$(DATA)/pre-deinstall
	chmod 0755 $(1)/$(DATA)/update
	$(INSTALL_DIR) $(1)/$(DATA)/release-keys
	$(INSTALL_DATA) $(XBOXDOWNLOAD_ROOT)/package/xboxdownload-openwrt-release.pem $(1)/$(DATA)/release-keys/
	printf '%s\n' ipk > $(1)/$(DATA)/package-format
	$(INSTALL_DATA) $(XBOXDOWNLOAD_ROOT)/docs/assets/logo.svg $(1)/www/luci-static/resources/$(SERVICE)/logo.svg
	mv $(1)/www/luci-static/resources/$(SERVICE) $(1)/www/luci-static/resources/$(ASSETS)
	sed -e "s/'require $(SERVICE)\\./'require $(ASSETS)./" -e "s|'$(SERVICE)/|'$(ASSETS)/|" \
		$(1)/www/luci-static/resources/view/$(SERVICE).js > $(1)/www/luci-static/resources/view/$(ASSETS).js
	rm $(1)/www/luci-static/resources/view/$(SERVICE).js
	sed 's/"path": "$(SERVICE)"/"path": "$(ASSETS)"/' $(1)/$(XBOXDOWNLOAD_MENU) > $(1)/$(XBOXDOWNLOAD_MENU).tmp
	mv $(1)/$(XBOXDOWNLOAD_MENU).tmp $(1)/$(XBOXDOWNLOAD_MENU)
endef

define Package/$(PKG_NAME)/conffiles
/etc/config/$(SERVICE)
endef

define Package/$(PKG_NAME)/postinst
#!/bin/sh
[ -z "$$IPKG_INSTROOT" ] || exit 0
exec /$(DATA)/post-install
endef

define Package/$(PKG_NAME)/prerm
#!/bin/sh
[ -z "$$IPKG_INSTROOT" ] || exit 0
/$(DATA)/pre-deinstall
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
