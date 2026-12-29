subdir-ccflags-y += -I$(DEVICE_MODULES_PATH)/include
subdir-ccflags-y += -include $(DEVICE_MODULES_PATH)/include/x6837_string_compat.h
export DEVICE_MODULES_PATH ?= $(abspath $(src)/../dm)
export BT_PLATFORM := connac1x
export CONNAC_VER := 1_0
export SEGMENT := SP
export TARGET_BUILD_VARIANT := user

obj-m += gpu/gpu_mali/mali_avalon/mali-r54p1/drivers/gpu/arm/midgard/
obj-m += connectivity/common/
obj-m += connectivity/gps/gps_stp/
obj-m += connectivity/bt/mt66xx/wmt/
obj-m += connectivity/wlan/adaptor/
obj-m += connectivity/wlan/core/gen4m/
