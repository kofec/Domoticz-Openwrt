#
# Copyright (C) 2016 - 2020  Stijn Tintel <stijn@linux-ipv6.be>
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=domoticz
PKG_VERSION_MAJOR:=2026.4
# Sources come from the openwrt branch of github.com/kofec/domoticz:
# upstream development plus our commits (OpenWrt build fixes, hardware
# selection, Enigma2, TinyTuya) instead of patches in this feed.
# PKG_VERSION_PATCH = upstream revision the branch sits on (6b964c3b).
# Every PKG_COMMIT is tagged openwrt-$(PKG_VERSION)-r<release> in the fork,
# so it stays downloadable after the branch is rebased.
PKG_VERSION_PATCH:=18736
PKG_COMMIT:=fa3ece1d933d3e4cc39ff4ccc1e6317695ec6a3e
PKG_VERSION:=$(PKG_VERSION_MAJOR).$(PKG_VERSION_PATCH)
PKG_RELEASE:=11

# The web server is the extern/libwebem submodule, which GitHub archive
# tarballs leave empty, so clone with git and pull in that one submodule
# (the other extern/ libraries come from OpenWrt packages). The libwebem
# version is whatever the fork commit pins; it is built in and linked
# statically. patches/ only fixes its dependency lookup.
PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/kofec/domoticz.git
PKG_SOURCE_VERSION:=$(PKG_COMMIT)
PKG_SOURCE_SUBMODULES:=extern/libwebem
PKG_SOURCE_SUBDIR:=$(PKG_NAME)-$(PKG_COMMIT)
PKG_SOURCE:=$(PKG_SOURCE_SUBDIR).tar.zst
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_COMMIT)
PKG_MIRROR_HASH:=34d5a931f0a19487946a68e388d7f602740b110aa3566914047dc78f17e6785e

PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=License.txt

PKG_BUILD_DEPENDS:=minizip cereal jwt-cpp DOMOTICZ-NG_PYTHON3:python3
PKG_BUILD_PARALLEL:=1
PKG_FIXUP:=autoreconf
# PKG_USE_MIPS16 is not honoured since 23.05, only PKG_BUILD_FLAGS is.
# lto = -flto=auto (parallel LTRANS) for compile and link.
PKG_BUILD_FLAGS:=no-mips16 lto gc-sections

# Hardware driver modules from cmake/HardwareModules.cmake in the fork,
# one DOMOTICZ-NG_HW_<NAME> option each in Config.in
DOMOTICZ_HW_MODULES := \
	1WIRE ACCUWEATHER AIRCONWITHME ALFENEVE ANNATHERMOSTAT ARILUX ATAGONE \
	BLEBOX BUIENRADAR COMM5 CURRENTCOST DAIKIN DARKSKY DAVISVANTAGE DENKOVI \
	EC3KMETER ECOCOMPTEUR ECODEVICES EHOUSE ENEVER ENIGMA2 TUYALAN ENOCEAN ENPHASE ETH8020 \
	EVEHICLE EVOHOME FRITZBOX GPIO HARMONYHUB HEOS HONEYWELL HTTPPOLLER I2C \
	ICYTHERMOSTAT INCOMFORT KMTRONIC KODI LIMITLESS LOGITECHMEDIASERVER \
	MATTER METEOROLOGISK METEOSTICK MITSUBISHIWF MOCHAD MQTTAUTODISCOVERY \
	MULTIFUN MYSENSORS NEFITEASY NEST NETATMO OCTOPRINT ONKYOAV OPENMETEO \
	OPENWEATHERMAP OPENWEBNET OTGW P1METER PANASONICTV PHILIPSHUE PIFACE \
	PINGER PVOUTPUT RAVEN REGO6XX RELAYNET RFLINK RFXCOM RTL433 S0METER \
	SATELINTEGRA SBFSPOT SHELLY SOLAREDGE SOLARMAX STERBOX SYSTEM TADO TE923 \
	TELEINFO TELLSTICK TOONTHERMOSTAT TTNMQTT USBTIN VISUALCROSSING \
	VOLCRAFTCO20 WINDDELEN WOL WUNDERGROUND XIAOMIGATEWAY YEELIGHT YOULESS \
	ZIBLUE

PKG_CONFIG_DEPENDS := \
	minizip cereal boost jwt-cpp \
	CONFIG_PACKAGE_DOMOTICZ-NG \
	CONFIG_DOMOTICZ-NG_PYTHON3 \
	CONFIG_DOMOTICZ-NG_OPENZWAVE \
	CONFIG_DOMOTICZ-NG_TELLDUS \
	CONFIG_DOMOTICZ-NG_HW_SELECT \
	$(foreach hw,$(DOMOTICZ_HW_MODULES),CONFIG_DOMOTICZ-NG_HW_$(hw))

CMAKE_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/domoticz-ng
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Open Source Home Automation System
  URL:=http://domoticz.com/
  MAINTAINER:=David Woodhouse <dwmw2@infradead.org>
  USERID:=domoticz=6144:domoticz=6144
  MENU:=1
  DEPENDS:= \
	+boost \
	+boost-system \
	+boost-thread \
	+jsoncpp \
	+libatomic \
	+libcurl \
	+DOMOTICZ-NG_PYTHON3:python3 \
	+DOMOTICZ-NG_OPENZWAVE:libopenzwave \
	+DOMOTICZ-NG_TELLDUS:telldus-core \
	+minizip \
	+lua5.3 \
	+libmosquitto \
	+libopenssl \
	+libsqlite3 \
	+libstdcpp \
	+zlib
endef

define Package/domoticz-ng/config
	source "$(SOURCE)/Config.in"
endef

define Package/domoticz-ng/description
  Domoticz is a Home Automation System that lets you monitor and configure various devices like: Lights, Switches, various sensors/meters like Temperature, Rain, Wind, UV, Electra, Gas, Water and much more. Notifications/Alerts can be sent to any mobile device.
endef

# CMAKE_FIND_ROOT_PATH_MODE_PACKAGE=ONLY: config-mode find_package() must
# not pick up the build host's cmake configs (e.g. an x86_64 jsoncpp).
# BUILD_SHARED_LIBS stays off, so libwebem is linked into the binary.
CMAKE_OPTIONS += \
	-DCMAKE_FIND_ROOT_PATH_MODE_PACKAGE=ONLY \
	-DUSE_BUILTIN_LIBWEBEM=ON \
	-DBoost_NO_BOOST_CMAKE=yes \
	-DGIT_SUBMODULE=no \
	-DCMAKE_BUILD_TYPE=Release \
	-DUSE_BUILTIN_MQTT=no \
	-DUSE_BUILTIN_SQLITE=no \
	-DUSE_BUILTIN_JSONCPP=no \
	-DUSE_BUILTIN_MINIZIP=no \
	-DUSE_BUILTIN_LIBFMT=no \
	-DUSE_BUILTIN_JWTCPP=no \
	-DUSE_LUA_STATIC=no \
	-DUSE_STATIC_BOOST=no \
	-DUSE_STATIC_LIBSTDCXX=no \
	-DUSE_STATIC_OPENZWAVE=no \
	-DUSE_OPENSSL_STATIC=no \
	-DWITH_LIBUSB=no

TARGET_CXXFLAGS += -DWITH_GPIO
TARGET_LDFLAGS += -latomic

# musl fortify-headers wrap vsnprintf in an always_inline function, and
# with LTO the final link fails on it (std::to_string: "inlining failed
# in call to 'always_inline' 'vsnprintf': function body can be overwritten
# at link time", openwrt/packages#29004). Upstream dropped LTO instead;
# we keep LTO and build without the fortify wrappers, as up to 18605-r2,
# where an explicit CMAKE_CXX_FLAGS happened to leave them out.
TARGET_CPPFLAGS := $(filter-out -I$(TOOLCHAIN_DIR)/include/fortify,$(TARGET_CPPFLAGS))

ifeq ($(CONFIG_DOMOTICZ-NG_PYTHON3),y)
CMAKE_OPTIONS += \
	-DUSE_PYTHON=YES \
	-DUSE_PYTHON_PLUGINS=YES
else
CMAKE_OPTIONS += \
	-DUSE_PYTHON=NO \
	-DUSE_PYTHON_PLUGINS=NO
endif

ifeq ($(CONFIG_DOMOTICZ-NG_OPENZWAVE),y)
CMAKE_OPTIONS += -DUSE_OPENZWAVE=YES
else
CMAKE_OPTIONS += -DUSE_OPENZWAVE=NO
endif

ifeq ($(CONFIG_DOMOTICZ-NG_TELLDUS),y)
CMAKE_OPTIONS += -DWITH_TELLDUSCORE=YES
else
CMAKE_OPTIONS += -DWITH_TELLDUSCORE=NO
endif

ifeq ($(CONFIG_DOMOTICZ-NG_HW_SELECT),y)
CMAKE_OPTIONS += \
	-DINCLUDE_HARDWARE_ALL=OFF \
	$(foreach hw,$(DOMOTICZ_HW_MODULES),-DINCLUDE_HARDWARE_$(hw)=$(if $(CONFIG_DOMOTICZ-NG_HW_$(hw)),ON,OFF))
endif

define Build/Prepare
	$(call Build/Prepare/Default)
	# Fix APPVERSION/APPDATE since we don't build from a git tree
	sed -i 's|#define APPVERSION.[^\]*\\|#define APPVERSION $(PKG_VERSION_PATCH)\\|' \
		$(PKG_BUILD_DIR)/getgit.cmake
	# git tarballs carry the commit time as every file's mtime
	COMMITDATE=`zstd -dcq $(DL_DIR)/$(PKG_SOURCE) | $(TAR) -tv --full-time | sed 's/.* \(20..-..-.. ..:..:..\) domoticz-.*/\1/;q'`; \
	COMMITTS=`date --date="$$$${COMMITDATE}" +%s`; \
	sed -i "s/#define APPDATE.*/#define APPDATE $$$${COMMITTS}\\\n\")/" $(PKG_BUILD_DIR)/getgit.cmake
ifneq ($(PKG_COMMIT),)
	sed -i "s/#define APPHASH.[^n]*n/#define APPHASH \"$(shell echo $(PKG_COMMIT) | cut -c1-8)\"\\\n/" $(PKG_BUILD_DIR)/getgit.cmake
	sed -i "s/#define APPHASH /#define APPHASH \\\/" $(PKG_BUILD_DIR)/getgit.cmake
	sed -i "s/$(shell echo $(PKG_COMMIT) | cut -c1-8)/$(shell echo $(PKG_COMMIT) | cut -c1-8)\\\/" $(PKG_BUILD_DIR)/getgit.cmake
endif
	# Remove unwanted scripts
	cd $(PKG_BUILD_DIR)/scripts && rm -rf \
		buienradar_rain_example.pl \
		_domoticz_main* \
		download_update.sh \
		dzVents/{.gitignore,documentation,examples,generated_scripts,data} \
		dzVents/runtime/{integration-tests,misc/smoothing.xlsx,tests} \
		logrotate/ \
		lua_parsers/example* \
		lua/*demo.lua \
		readme.txt \
		restart_domoticz \
		templates/All.Python \
		update_domoticz \
		domoticz.conf
	# Remove *.md
	cd $(PKG_BUILD_DIR) && $(FIND) -name '*.md' -delete
endef

define Package/domoticz-ng/install
	$(INSTALL_DIR) $(1)/etc/config $(1)/etc/hotplug.d/tty $(1)/etc/init.d $(1)/etc/domoticz/plugins
	$(INSTALL_BIN) ./files/domoticz.hotplug $(1)/etc/hotplug.d/tty/domoticz
	$(INSTALL_BIN) ./files/domoticz.init $(1)/etc/init.d/domoticz
	$(INSTALL_CONF) ./files/domoticz.config $(1)/etc/config/domoticz
	$(INSTALL_DIR) $(1)/usr/share/domoticz $(1)/usr/bin
	$(CP) $(PKG_INSTALL_DIR)/usr/dzVents $(1)/usr/share/domoticz/dzVents
	$(CP) $(PKG_INSTALL_DIR)/usr/scripts $(1)/etc/domoticz/scripts
	ln -sf /var/lib/domoticz/dzVents/generated_scripts $(1)/etc/domoticz/scripts/dzVents
	ln -sf /var/lib/domoticz/dzVents/data $(1)/etc/domoticz/scripts/dzVents
	$(CP) $(PKG_INSTALL_DIR)/usr/www $(1)/usr/share/domoticz/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/domoticz $(1)/usr/bin/domoticz
	# compress static web content
	find $(1)/usr/share/domoticz/www -name "*.css" -exec gzip -9 {} \;
	find $(1)/usr/share/domoticz/www -name "*.js" -exec gzip -9 {} \;
	gzip -9 $(1)/usr/share/domoticz/www/*.html
	gzip -9 $(1)/usr/share/domoticz/www/secpanel/*.html
	find $(1)/usr/share/domoticz/www/views -name "*.html" -exec sh -c 'grep -q "<\!--#embed" {} || gzip -9 {}' \;
endef

define Package/domoticz-ng/conffiles
/etc/config/domoticz
/var/lib/domoticz/
/etc/domoticz/
endef

$(eval $(call BuildPackage,domoticz-ng))

