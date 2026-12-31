NAME = 450.soplex
SRCS = $(addprefix src/, changesoplex.cc didxset.cc dsvector.cc dvector.cc enter.cc \
	 example.cc factor.cc forest.cc idxset.cc leave.cc lpcolset.cc lprow.cc \
	 lprowset.cc message.cc mpsinput.cc nameset.cc slufactor.cc solve.cc \
	 soplex.cc spxaggregatesm.cc spxbasis.cc spxbounds.cc spxchangebasis.cc \
	 spxdefaultpr.cc spxdefaultrt.cc spxdefines.cc spxdesc.cc spxdevexpr.cc \
	 spxequilisc.cc spxfastrt.cc spxgeneralsm.cc spxharrisrt.cc \
	 spxhybridpr.cc spxid.cc spxio.cc spxlp.cc spxlpfread.cc spxmpsread.cc \
	 spxmpswrite.cc spxparmultpr.cc spxquality.cc spxredundantsm.cc \
	 spxrem1sm.cc spxscaler.cc spxshift.cc spxsolve.cc spxsolver.cc \
	 spxstarter.cc spxsteeppr.cc spxsumst.cc spxvecs.cc spxvectorst.cc \
	 spxweightpr.cc spxweightst.cc ssvector.cc svector.cc svset.cc timer.cc \
	 unitvector.cc update.cc updatevector.cc vector.cc vsolve.cc)
CFLAGS += -std=c++03
# ICC doesn't support -std=c++03; use -std=c++98 instead
ifneq ($(findstring icc,$(CC)),)
CFLAGS := $(subst -std=c++03,-std=c++98,$(CFLAGS))
CFLAGS += -fp-model precise
endif
LD_CXX = 1
include ../Makefile.apps
include ../Makefile.run

# Only the reference may have a legacy suffix. The run scripts always write .stderr.
stderr_ref = $(firstword $(wildcard $(1).stderr $(basename $(1)).mps.stderr $(basename $(1)).mps.info) $(1).stderr)

# check_soplex(output stem, stdout reltol, stderr reltol)
define check_soplex
	$(call check_single_result,$(call SPECDIFF,--abstol 1e-05 --reltol $(2) --obiwan, \
		$(RUN_DIR)/$(1).out,data/$(@:-cmp=)/output/$(1).out),$(1).out) \
	$(call check_single_result,$(call SPECDIFF,--abstol 20 --reltol $(3) --obiwan, \
		$(RUN_DIR)/$(1).stderr,$(call stderr_ref,data/$(@:-cmp=)/output/$(1))),$(1).stderr)
endef

test-cmp:
	@total=0; success=0; failed=0; \
	$(call check_soplex,test,0.0001,10) \
	$(call check_all_result)

train-cmp:
	@total=0; success=0; failed=0; \
	$(call check_soplex,pds-20.mps,20,0.0001) \
	$(call check_soplex,train,20,0.0001) \
	$(call check_all_result)

ref-cmp:
	@total=0; success=0; failed=0; \
	$(call check_soplex,pds-50.mps,0.02,0.0001) \
	$(call check_soplex,ref,0.02,0.0001) \
	$(call check_all_result)
include Makefile.deps
