SUN_BASE_DTB += ../qcom/sun.dtb ../qcom/sun-v2.dtb ../qcom/sunp.dtb ../qcom/sunp-v2.dtb \
                ../qcom/sun-tp.dtb ../qcom/sun-tp-v2.dtb ../qcom/sunp-tp.dtb ../qcom/sunp-tp-v2.dtb \
                ../qcom/tuna.dtb ../qcom/tuna7.dtb ../qcom/tunap.dtb \
                ../qcom/kera.dtb ../qcom/kerap.dtb

ifeq ($(CONFIG_DODGE_DTB),y)
OPLUS_SUN_BOARDS += dodge-23821-sun-overlay.dtbo\
                    dodge-23821-sun-overlay-T0.dtbo\
                    dodge-23893-sun-overlay.dtbo\
                    dodge-23893-sun-overlay-T0.dtbo
else ifeq ($(CONFIG_ERHAI_DTB),y)
OPLUS_SUN_BOARDS += erhai-24924-sun-overlay.dtbo\
                    erhai-24924-sun-overlay-DVT.dtbo\
                    erhai-24926-sun-overlay.dtbo\
                    erhai-24926-sun-overlay-DVT.dtbo\
                    erhai-24976-sun-overlay.dtbo\
                    erhai-24976-sun-overlay-DVT.dtbo\
                    erhai-24976-eu-sun-overlay.dtbo\
                    erhai-24976-eu-sun-overlay-DVT.dtbo\
                    erhai-24974-sun-overlay.dtbo\
                    erhai-24974-eu-sun-overlay.dtbo
else ifeq ($(CONFIG_HUMMER_DTB),y)
OPLUS_SUN_BOARDS += hummer-24811-sun-overlay.dtbo
else ifeq ($(CONFIG_PAGANI_DTB),y)
OPLUS_SUN_BOARDS += pagani-24821-sun-overlay.dtbo\
                    pagani-24875-sun-overlay.dtbo
else ifeq ($(CONFIG_PILOTI_DTB),y)
OPLUS_SUN_BOARDS += piloti-24620-sun-overlay.dtbo
else ifeq ($(CONFIG_PISTA_DTB),y)
OPLUS_SUN_BOARDS += pista-24600-sun-overlay.dtbo
else ifeq ($(CONFIG_KTM_DTB),y)
OPLUS_SUN_BOARDS += ktm-24851-sun-overlay-gauge-ti.dtbo\
                    ktm-24851-sun-overlay-gauge-mpc.dtbo\
                    ktm-24851-sun-overlay-gauge-ti-dvt2.dtbo
else ifeq ($(CONFIG_VOLKSWAGEN_DTB),y)
OPLUS_SUN_BOARDS += volkswagen-24816-sun-overlay.dtbo\
                    volkswagen-24885-sun-overlay-IN-T0.dtbo\
                    volkswagen-24885-sun-overlay-IN.dtbo\
                    volkswagen-24885-sun-overlay-EU.dtbo
endif

ifeq ($(CONFIG_ARCH_SUN),y)
dtb-y += $(OPLUS_SUN_BOARDS) $(SUN_BASE_DTB)
endif

# waffle (OnePlus 12, pineapple), restored from the 6.1 tree
PINEAPPLE_BASE_DTB += ../qcom/pineapple.dtb ../qcom/pineapple-v2.dtb
PINEAPPLE_APQ_BASE_DTB += ../qcom/pineapplep.dtb ../qcom/pineapplep-v2.dtb

ifeq ($(CONFIG_WAFFLE_DTB),y)
OPLUS_PINEAPPLE_BOARDS += waffle-22825-pineapple-overlay.dtbo\
                          waffle-22825-pineapple-overlay-EVB.dtbo\
                          waffle-22825-pineapple-overlay-EVT1.dtbo\
                          waffle-22877-pineapple-overlay.dtbo\
                          waffle-22877-pineapple-overlay-EVB.dtbo\
                          waffle-22877-pineapple-overlay-EVT1.dtbo
endif

ifeq ($(CONFIG_ARCH_PINEAPPLE),y)
dtb-y += $(OPLUS_PINEAPPLE_BOARDS) $(PINEAPPLE_BASE_DTB) $(PINEAPPLE_APQ_BASE_DTB)
endif

always-y        := $(dtb-y)
subdir-y        := $(dts-dirs)
clean-files     := *.dtb *.dtbo
