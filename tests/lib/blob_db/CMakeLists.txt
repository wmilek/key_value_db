# Copyright (c) 2026
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(blob_db_test)

# The repository is a Zephyr module (see zephyr/module.yml): its top-level
# CMakeLists already adds lib/ and exports include/, and the blob_db library
# is built and linked automatically when CONFIG_BLOB_DB=y. Re-adding lib/
# here would create a duplicate `blob_db` target, so we only add the test.
target_sources(app PRIVATE src/main.c)
# blob_db_maintain(), its work-queue helper and the library lock.
target_sources(app PRIVATE src/maint.c)
# Power cuts during a compaction, injected under the store seam by the flash
# simulator, so they hold on every backend.
target_sources(app PRIVATE src/power_cut.c)
target_sources(app PRIVATE src/torn_append.c)
# Slots a newer build wrote, and what compaction may drop past the log's end.
target_sources(app PRIVATE src/foreign_slot.c)
# The major-5 master: header, record log, rotation, mount's doubt rules.
target_sources(app PRIVATE src/master_log.c)
# Delta slots: values against a model, and power cuts inside delta appends and
# inside compactions that rewrite chains.
target_sources_ifdef(CONFIG_BLOB_DB_DELTA app PRIVATE src/delta.c)
target_sources(app PRIVATE src/slot_index_clock.c)
# The UBI backend's own behaviour: refusing a substrate it cannot read, and the
# application hooks of <app/lib/blob_db_ubi.h>.
target_sources_ifdef(CONFIG_BLOB_DB_BACKEND_UBI app PRIVATE src/ubi.c)
# Forgeries against an authenticated or encrypted store (CONFIG_BLOB_DB_PROTECT).
target_sources_ifdef(CONFIG_BLOB_DB_PROTECTED app PRIVATE src/protect.c)
