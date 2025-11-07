# Builds either a recovery image (Tahoe-recovery.img) or a full installer (Tahoe-full.img) for Tahoe.

# To build the full installer you must run this on macOS.
# The recovery can be built on either macOS or Linux.

# For Ubuntu (or similar Linux distribution) you'll need to run this first to get the required packages:
# sudo apt install qemu-utils make

# For macOS you'll probably need to run xcode-select --install to get the commandline tools

TAHOE_APP=/Applications/Install\ macOS\ Tahoe.app

LINUX_TOOLS = qemu-img

OS :=
UNAME_S := $(shell uname -s)

ifeq ($(UNAME_S),Darwin)
	OS = MACOS
endif

# If this is Linux make sure we have all our build tools available:
ifeq ($(OS),)
	K := $(foreach exec,$(LINUX_TOOLS),\
			$(if $(shell which $(exec)),some string,$(error "Missing required $(exec) tool for build")))
endif

all: Tahoe-recovery.img

%.img : %.dmg
	ln $< $@ || cp $< $@

ifeq ($(OS),MACOS)

Tahoe-full.dmg : $(TAHOE_APP)
	hdiutil create -o "$@" -size 20g -layout GPTSPUD -fs HFS+J
	hdiutil attach -noverify -mountpoint /Volumes/install_build "$@"
	sudo "$</Contents/Resources/createinstallmedia" --volume /Volumes/install_build --nointeraction
	hdiutil detach "/Volumes/Install macOS Tahoe"

# Avoid redownloading Tahoe if the app already exists
ifeq (,$(wildcard $(TAHOE_APP)))
$(TAHOE_APP) : InstallAssistant.pkg
	sudo installer -pkg $< -target /
endif

else

Tahoe-full.dmg :
	$(error "Building a full installer requires this script to be run on macOS, run 'make Tahoe-recovery.img' instead")

endif

Tahoe-recovery.dmg : com.apple.recovery.boot/BaseSystem.dmg
	rm -f $@
ifeq ($(OS),MACOS)
	hdiutil convert $< -format UDRW -o $@
else
	qemu-img convert $< -O raw $@
endif

com.apple.recovery.boot/BaseSystem.dmg :
	../../fetch-macOS-v2.py --action download --board-id Mac-4B682C642B45593E --os latest

InstallAssistant.pkg :
	../../backups/fetch-macOS.py --version latest --title "macOS Tahoe"

clean :
	rm -f SharedSupport.dmg InstallAssistant.pkg Tahoe-recovery.img Tahoe-full.img Tahoe-recovery.dmg Tahoe-full.dmg
	rm -rf content com.apple.recovery.boot
