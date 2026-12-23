# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][keepachangelog] and this project adheres to [Semantic Versioning][semver].

## Unreleased

### Changed

- Vehicle marks and models specs

## v5.40.0

### Added

- Source `insurance.history.base.kasko`
- Field with path `insurance_history.kasko.contracts.items[].contract.addendum_number_key`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].is_accident_reported_without_police`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].vehicle.identifiers.body`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].culprit.vehicle.identifiers.*`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].victim.vehicle.identifiers.*`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].other_vehicles.items[].identifiers.*`
- Field with path `insurance_history.kasko.statements.items[].accident.address`
- Field with path `insurance_history.kasko.statements.items[].is_accident_reported_without_police`
- Field with path `insurance_history.kasko.statements.items[].loss_types.items[].name`
- Field with path `insurance_history.kasko.statements.items[].vehicle_damaged_parts.items[].name`
- Field with path `insurance_history.kasko.statements.items[].vehicle.identifiers.body`
- Field with path `insurance_history.kasko.statements.items[].vehicle.identifiers.chassis`
- Field with path `insurance_history.kasko.statements.items[].culprit.vehicle.identifiers.*`
- Field with path `insurance_history.kasko.statements.items[].victim.vehicle.identifiers.*`
- Field with path `insurance_history.kasko.statements.items[].other_vehicles.items[].identifiers.*`

### Changed

- Field with path `insurance_history.date.update` also fillable by `insurance.history.base.kasko`
- Field with path `insurance_history.kasko.actuality.date` also fillable by `insurance.history.base.kasko`
- Existing KASKO statement/contract statement fields also fillable by `insurance.history.base.kasko`

## v5.39.0

### Added

- Source `insurance.history.base.osago`
- Field with path `insurance_history.osago.contracts.items[].policy.series`
- Field with path `insurance_history.osago.contracts.items[].policy.number`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].vehicle_count`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].accident.address_gar`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].claim_application_date`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].accident.is_glonass_accident`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].is_offender_liable`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].is_transfer_right_claim`
- Field with path `insurance_history.osago.statements.items[].vehicle_count`
- Field with path `insurance_history.osago.statements.items[].accident.address_gar`
- Field with path `insurance_history.osago.statements.items[].claim_application_date`
- Field with path `insurance_history.osago.statements.items[].accident.is_glonass_accident`
- Field with path `insurance_history.osago.statements.items[].is_offender_liable`
- Field with path `insurance_history.osago.statements.items[].is_transfer_right_claim`
- Field with path `insurance_history.osago.contracts.items[].vehicle.identifiers.reg_num`

### Changed

- Fields `accidents.insurance_statements.*` also fillable by `insurance.history.base.osago`
- Field with path `insurance_history.date.update` also fillable by `insurance.history.base.osago`
- Field with path `insurance_history.osago.actuality.date` also fillable by `insurance.history.base.osago`
- OSAGO statement/contract statement fields also fillable by `insurance.history.base.osago`

## v5.38.0

### Changed

- Field with path `restrictions.registration_actions.items[].date.start` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].initiator.name` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].initiator.region.name` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.type` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.reason` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.number` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.executive_procedure` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].actuality.date` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.contact` also fillable by `wanted.restrict.basalt`

## v5.37.0

### Added

- Field with path `recall_campaigns.items[].recall_campaign_works.status`
- Field with path `recall_campaigns.items[].recall_campaign_works.date`

## v5.36.0

### Changed

- Vehicle marks and models specs

## v5.35.0

### Added

- Source `base.yukonit`

### Changed

- Fields `accidents.history.*` and `accidents.has_accidents` are fillable by `base.yukonit`
- Field with path `accidents.history.items[].other_participants[].vehicle.identifiers.vin` is fillable by `base.yukonit`

## v5.34.0

### Added

- Field with path `accidents.insurance_statements.date.update`
- Field with path `accidents.insurance_statements.items[].accident.date`
- Field with path `accidents.insurance_statements.items[].accident.address`
- Field with path `accidents.insurance_statements.items[].accident.is_europrotocol`
- Field with path `accidents.insurance_statements.items[].accident.vehicle_role`
- Field with path `accidents.insurance_statements.items[].accident.extent_of_damage`
- Field with path `accidents.insurance_statements.items[].insurance_type`
- Field with path `accidents.insurance_statements.items[].is_total`

### Changed

- Field with path `insurance_history.osago.contracts.items[].statements.items[].decisions.items[].extent_of_damage.value` is not fillable by `insurance.history.base`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].decisions.items[].extent_of_damage.description` is not fillable by `insurance.history.base`

## v5.33.0

### Added

- Field with path `insurance_history.osago.contracts.items[].statements.items[].decisions.items[].extent_of_damage.value`
- Field with path `insurance_history.osago.contracts.items[].statements.items[].decisions.items[].extent_of_damage.description`

## v5.32.0

### Added

- Source `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].date.from` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].date.to` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].doc.number` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].doc.type` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].inspection.place` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].reg_num` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.items[].actuality.date` also fillable by `diagnostic.cards.eko`
- Field with path `diagnostic_cards.date.update` also fillable by `diagnostic.cards.eko`
- Field with path `mileages.items[].date.event` also fillable by `diagnostic.cards.eko`
- Field with path `mileages.items[].mileage` also fillable by `diagnostic.cards.eko`
- Field with path `mileages.items[].actuality.date` also fillable by `diagnostic.cards.eko`

## v5.31.0

### Added

- Source `customs.fts.fee`
- Fields `customs.history.items[].utilization_tax.office.code`, `customs.history.items[].utilization_tax.date`, `customs.history.items[].utilization_tax.is_personal_use`
- Field `customs.history.items[].utilization_tax.status` also fillable by `customs.fts.fee`
- Field `customs.history.date.update` also fillable by `customs.fts.fee`

## v5.30.0

### Changed

- Vehicle marks and models specs

## v5.29.0

### Changed

- Vehicle marks and models specs

## v5.28.0

### Added

- Source `wanted.restrict.basalt`
- Field with path `stealings.is_wanted` also fillable by `wanted.restrict.basalt`
- Field with path `stealings.date.update` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.date.update` also fillable by `wanted.restrict.basalt`
- Field with path `restrictions.registration_actions.has_restrictions` also fillable by `wanted.restrict.basalt`

## v5.27.0

### Removed

- Field with path `pledge_pledgors.items[].pledgors[].is_multi_pledgor`
- Field with path `pledge_pledgors.items[].pledgees[].is_multi_pledgor`

## v5.26.0

### Added

- Source `pledgors.registry`
- Fields with path `pledge_pledgors.*`

## v5.25.0

### Changed

- Vehicle marks and models specs

## v5.24.1

### Fixed

- Consistency [json-schema.json](reports/default/json-schema.json) and [fields_list.json](fields/default/fields_list.json)

## v5.24.0

### Added

- Field with path `insurance_history.osago.contracts.items[].drivers.items[].last_name`
- Field with path `insurance_history.osago.contracts.items[].drivers.items[].first_name`
- Field with path `insurance_history.osago.contracts.items[].drivers.items[].middle_name`
- Field with path `insurance_history.osago.contracts.items[].drivers.items[].dob`
- Field with path `insurance_history.osago.contracts.items[].drivers.items[].country_info`
- Field with path `insurance_history.osago.contracts.items[].drivers.items[].doc_type_info`
- Field with path `insurance_history.osago.contracts.items[].vehicle.identifiers.body`
- Field with path `insurance_history.osago.contracts.items[].vehicle.identifiers.chassis`
- Field with path `insurance_history.osago.contracts.items[].vehicle.identifiers.vin`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].last_name`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].first_name`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].middle_name`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].dob`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].country_info`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].drivers.items[].doc_type_info`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].accident.address`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].loss_types.items[].name`
- Field with path `insurance_history.kasko.contracts.items[].statements.items[].vehicle_damaged_parts.items[].name`
- Field with path `insurance_history.kasko.contracts.items[].vehicles.items[].risks_by_insurance_kind.items[].risks.items[].type_info.items[].type`

## v5.23.0

### Added

- Source `insurance.history.base`
- Fields with path `insurance_history.*`

### Changed

- Update `nodejs` version in CI to `20`
- Update `actions/setup-node` in CI to `v4`

## v5.22.0

### Removed

- Field `identifiers.vehicle.reg_num` not fillable by `base.granit`
- Field `identifiers.vehicle.pts` not fillable by `base.granit`
- Field `identifiers.vehicle.chassis` not fillable by `base.granit`
- Field `identifiers_masked.vehicle.reg_num` not fillable by `base.granit`
- Field `identifiers_masked.vehicle.pts` not fillable by `base.granit`
- Field `identifiers_masked.vehicle.chassis` not fillable by `base.granit`
- Field `tech_data.engine.model.name` not fillable by `base.granit`
- Field `additional_info.vehicle.passport.number` not fillable by `base.granit`

## v5.21.0

### Added

- Source `pledge.online`
- Fields with path `pledges.*` also fillable by `pledge.online`

## v5.20.0

### Added

- Source `base.granit`

## v5.19.0

### Added

- Field with path `stealings.is_wanted` also fillable by `base.basalt`
- Field with path `stealings.date.update` also fillable by `base.basalt`

## v5.18.0

### Added

- Source `autobase.repairs.history.registry`
- Fields with path `repairs.history.*` also fillable by `autobase.repairs.history.registry`
- Fields with path `mileages.*` also fillable by `autobase.repairs.history.registry`

## v5.17.0

### Changed

- Vehicle marks spec. Motorcycle models specs

## v5.16.0

### Removed

- Source `fines.base.dln`

## v5.15.0

### Changed

- Vehicle marks and models specs

## v5.14.0

### Added

- Source `insurance.antifraud.probability.score`
- Field with path `insurance_antifraud_scores.pre_insurance_osago.victim_score.value`
- Field with path `insurance_antifraud_scores.pre_insurance_osago.guilty_score.value`
- Field with path `insurance_antifraud_scores.pre_insurance_osago.fraud_category_segmentations.value`
- Field with path `insurance_antifraud_scores.pre_insurance_osago.fraud_category_segmentations.reason`

## v5.13.0

### Changed

- Vehicle marks and models specs

## v5.12.0

### Added

- Field with path `pledges.items[].pledgors[].tin`
- Field with path `pledges.items[].pledgees[].tin`

## v5.11.0

### Added

- Source `ads_exposition`
- Field with path `ads_exposition.min_seconds`
- Field with path `ads_exposition.max_seconds`
- Field with path `ads_exposition.avg_seconds`
- Field with path `ads_exposition.median_seconds`
- Field with path `ads_exposition.date.update`

## v5.10.0

### Removed

- Source `driver.mileages`
- Fields with path `additional_info.driver.*`

## v5.9.0

### Added

- Field with path `insurance_scores.payout.value`
- Field with path `insurance_scores.pvu_payout_delta.value`
- Field with path `insurance_scores.pvu_accident_probability.value`

## v5.8.0

### Changed

- Vehicle marks and models specs

## v5.7.0

### Added

- Source `elpts.online`

### Changed

- Field with path `identifiers.vehicle.pts` also fillable by `elpts.online`
- Field with path `identifiers_masked.vehicle.pts` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.passport.number` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.passport.type` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.passport.status` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.utilization_tax` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.customs_registration` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.restriction.customs` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.restriction.other` also fillable by `elpts.online`

## v5.6.0

### Changed

- Vehicle marks and models specs

## v5.5.0

### Changed

- Vehicle marks and models specs

## v5.4.0

### Changed

- Field with path `images.photos.items[].vehicle.brand.name` also fillable by `images.archive`
- Field with path `images.photos.items[].vehicle.model.name` also fillable by `images.archive`

## v5.3.0

### Changed

- Vehicle marks and models specs

## v5.2.0

### Removed

- Field with path `additional_info.vehicle.passport.date.receive`
- Fields with path `additional_info.vehicle.owner.geo.*`

## v5.1.0

### Added

- Source `new.vehicle.price`
- Field with path `market_prices.new_vehicle.items[].amount.max`
- Field with path `market_prices.new_vehicle.items[].amount.min`
- Field with path `market_prices.new_vehicle.items[].amount.optimal`
- Field with path `market_prices.new_vehicle.items[].currency.type`
- Field with path `market_prices.new_vehicle.date.update`

## v5.0.0

### Removed

- Fields with path `registration_actions.*`
- Field with path `identifiers.vehicle.sts`
- Field with path `identifiers_masked.vehicle.sts`
- Field with path `additional_info.vehicle.sts.date.receive`

## v4.7.0

### Removed

- Source `elpts.online`

## v4.6.0

### Added

- Field with path `ownership.history.items[].days`
- Field with path `ownership.history.items[].duration_iso`

## v4.5.0

### Added

- Field with path `leasings.items[].messages[].lessees[].company.name`
- Field with path `leasings.items[].messages[].lessees[].company.type`
- Field with path `leasings.items[].messages[].lessees[].company.tin`
- Field with path `leasings.items[].messages[].lessees[].company.ogrn`

## v4.4.0

### Changed

- Vehicle marks and models specs

## v4.3.0

### Removed

- Source `eaisto.basalt`
- Source `pledge.online`

### Changed

- Fields `identifiers.*` not fillable by `eaisto.basalt` anymore
- Fields `identifiers_masked.*` not fillable by `eaisto.basalt` anymore
- Fields `diagnostic_cards.*` not fillable by `eaisto.basalt` anymore
- Fields `mileages.*` not fillable by `eaisto.basalt` anymore
- Fields `pledges_online.*` not fillable by `pledge.online` anymore

## v4.2.0

### Added

- Source `gots.online`
- Field with path `gots_auctions.is_placed`

### Changed

- Field with path `gots_auctions.date.update` also fillable by `gots.online`

## v4.1.0

### Removed

- Source `fines.base.ext`

### Changed

- Field `fines.has_fines` not fillable by `fines.base.ext` anymore
- Field `fines.date.update` not fillable by `fines.base.ext` anymore
- Fields `fines.items[].*` not fillable by `fines.base.ext` anymore

## v4.0.0

### Changed

- Field `leasings.items[].tin` not fillable by `base` anymore
- Field `leasings.items[].company.name` not fillable by `base` anymore
- Field `leasings.items[].lessor.company.name` not fillable by `base` anymore
- Field `leasings.items[].date.event` not fillable by `base` anymore
- Field `leasings.used_in_leasing` not fillable by `base` anymore
- Field `leasings.date.update` not fillable by `base` anymore

### Removed

- Field with path `registration_actions.items[].owner.phone_number`
- Field with path `registration_actions.items[].geo.street`
- Field with path `registration_actions.items[].geo.house`
- Field with path `additional_info.vehicle.owner.phone_number`
- Field with path `additional_info.vehicle.passport.org.name`
- Field with path `additional_info.vehicle.notes`
- Field with path `identifiers.manufacture.vin`

## v3.164.0

### Fixed

- Value `customs.base` in enum `mileages.items[].filled_by.source`

## v3.163.0

### Removed

- Sources:
  - `base.alt`
  - `base.ext`
  - `base.registry`
  - `base.registry.retry`
  - `fines.madiampp`
  - `gibdd.diagnostic.cards`
  - `gots.history`
  - `ramiosago.base`
  - `ramiosago.base.ext`
  - `repairs.history`
  - `rsaosago.base.ext`
  - `rsaosago.base.history`

## v3.162.0

### Removed

- Source `fssp.base`

### Changed

- Disabled source with name `customs.base`
- Disabled source with name `insurance.dtp`
- Disabled source with name `insurance.dtp.basalt`
- Disabled source with name `insurance.registry`
- Disabled source with name `owner.taxi.history`
- Field `additional_info.vehicle.owner.enforcement_proceedings.has_proceedings` not fillable by `fssp.base` anymore
- Field `tech_data.brand.name.original` not fillable by `customs.base` anymore
- Fields `identifiers.*` not fillable by `customs.base` anymore
- Fields `identifiers_masked.*` not fillable by `customs.base` anymore
- Fields `tech_data.*` not fillable by `customs.base` anymore
- Fields `customs.history.*` not fillable by `customs.base` anymore
- Fields `mileages.items[].*` not fillable by `customs.base` anymore
- Fields `accidents.*` not fillable by `insurance.dtp` anymore
- Fields `accidents.*` not fillable by `insurance.dtp.basalt` anymore
- Fields `accidents.*` not fillable by `insurance.registry` anymore
- Fields `additional_info.vehicle.owner.taxi_history.*` not fillable by `owner.taxi.history` anymore

## v3.161.0

### Changed

- Vehicle marks and models specs

## v3.160.0

### Changed

- Field `accidents.has_accidents` also fillable by:
  - `gibdd.dtp`
  - `dtp.registry`
  - `insurance.dtp`
  - `insurance.dtp.basalt`
  - `insurance.registry`
  - `insurance.vehicle.registry`
  - `gibdd.stat.registry`

## v3.159.0

### Added

- Identifier type `PIN`

## v3.158.0

### Added

- Source `fines.registry.batch`
- Fields with path `fines.*` also fillable by `fines.registry.batch`

## v3.157.0

### Added

- Source `pledge.online`
- Field with path `pledges_online.count`
- Field with path `pledges_online.in_pledge`
- Field with path `pledges_online.date.update`
- Field with path `pledges_online.items[].type`
- Field with path `pledges_online.items[].number`
- Field with path `pledges_online.items[].date.event`
- Field with path `pledges_online.items[].pledgors[].name`
- Field with path `pledges_online.items[].pledgors[].type`
- Field with path `pledges_online.items[].pledgors[].dob`
- Field with path `pledges_online.items[].pledgees[].name`
- Field with path `pledges_online.items[].pledgees[].type`
- Field with path `pledges_online.items[].pledgees[].dob`

## v3.156.0

### Added

- Identifier type `SEN`

## v3.155.0

### Added

- Source `insurance.event.probability.score`
- Field with path `insurance_scores.accident_probability.value`

## v3.154.0

### Added

- Source `carsharing.base`
- Field with path `carsharing.items[].company.tin`
- Field with path `carsharing.items[].company.type`
- Field with path `carsharing.used_in_carsharing`
- Field with path `carsharing.date.update`

## v3.153.0

### Changed

- Vehicle marks and models specs

## v3.152.0

### Added

- Source `vin.decoder`
- Field with path `tech_data.filled_by.provider`

### Changed

- Field with path `tech_data.brand.id` also fillable by `vin.decoder`
- Field with path `tech_data.brand.name.original` also fillable by `vin.decoder`
- Field with path `tech_data.brand.name.normalized` also fillable by `vin.decoder`
- Field with path `tech_data.model.id` also fillable by `vin.decoder`
- Field with path `tech_data.model.name.original` also fillable by `vin.decoder`
- Field with path `tech_data.model.name.normalized` also fillable by `vin.decoder`
- Field with path `tech_data.year` also fillable by `vin.decoder`
- Field with path `tech_data.engine.fuel.type` also fillable by `vin.decoder`
- Field with path `tech_data.engine.fuel.type_id` also fillable by `vin.decoder`
- Field with path `tech_data.engine.volume` also fillable by `vin.decoder`
- Field with path `tech_data.engine.power.hp` also fillable by `vin.decoder`
- Field with path `tech_data.engine.power.kw` also fillable by `vin.decoder`
- Field with path `tech_data.wheel.position` also fillable by `vin.decoder`
- Field with path `tech_data.wheel.position_id` also fillable by `vin.decoder`
- Field with path `tech_data.wheel.position_code` also fillable by `vin.decoder`
- Field with path `tech_data.date.update` also fillable by `vin.decoder`

## v3.151.1

### Changed

- Text of filed descriptions `arbitration.items[].*`

## v3.151.0

### Added

- Source `fines.base.uin`
- Source `fines.base.dln`

### Changed

- Field with path `fines.items[].date.event` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].date.accident` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].article.code` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].article.description` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].uin` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].description` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].vendor.name` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].vendor.type` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].vendor.code` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].amount.value` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].amount.total` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].discount.percent` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].discount.date.end` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].need_payment` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].is_paid` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.user.name` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.user.tin` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.user.kpp` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.bank.account.number` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.bank.name` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.payment.purpose` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.kbk` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].wire.okato` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].location.raw` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].location.coordinates` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].fssp.enforcement_proceeding.number` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].fssp.enforcement_proceeding.contact` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].payer.name` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].payer.identifier.type` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.items[].payer.identifier.number` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.date.update` also fillable by `fines.base.uin` and `fines.base.dln`
- Field with path `fines.has_fines` also fillable by `fines.base.uin` and `fines.base.dln`

## v3.150.0

### Added

- Source `elpts.online`
- Field with path `additional_info.vehicle.passport.type`
- Field with path `additional_info.vehicle.passport.status`
- Field with path `additional_info.vehicle.utilization_tax`
- Field with path `additional_info.vehicle.customs_registration`
- Field with path `additional_info.vehicle.restriction.customs`
- Field with path `additional_info.vehicle.restriction.other`

### Changed

- Field with path `identifiers.vehicle.pts` also fillable by `elpts.online`
- Field with path `identifiers_masked.vehicle.pts` also fillable by `elpts.online`
- Field with path `additional_info.vehicle.passport.number` also fillable by `elpts.online`

## v3.149.0

### Changed

- Disabled source with name `references.oats`
- Field with path `additional_info.catalog.oats.*` not fillable by `references.oats` anymore

## v3.148.0

### Added

- Source `repairs.history.registry`

### Changed

- Field with path `repairs.history.date.update` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].number.calculation` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].date.calculation` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].cost.total` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].cost.parts` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].cost.paint` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].cost.labour` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].car.manufacturer` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].car.model` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].car.sub_model` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].task_process` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].repairer.type` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].repairer.description` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].assessor.name` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].insurer.name` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].mileage` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].details.count` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].details.items[].name` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].details.items[].repair.method` also fillable by `repairs.history.registry`
- Field with path `repairs.history.items[].details.items[].repair.description` also fillable by `repairs.history.registry`
- Field with path `mileages.items[].date.event` also fillable by `repairs.history.registry`
- Field with path `mileages.items[].mileage` also fillable by `repairs.history.registry`
- Field with path `mileages.items[].actuality.date` also fillable by `repairs.history.registry`

## v3.147.0

### Changed

- Vehicle marks and models specs

## v3.146.0

### Changed

- Field with path `fines.items[].location.coordinates` also fillable by `fines.registry`

## v3.145.0

### Changed

- Field with path `tech_data.year` also fillable by `customs.base`

## v3.144.1

### Fixed

- Duplicates of source names in `fields_list.json`

### Added

- Tests on preventing duplicates of source names in `fields_list.json`

## v3.144.0

### Added

- Field with path `customs.history.items[].owner.tin`
- Field with path `customs.history.items[].country.from.code`
- Field with path `customs.history.items[].country.to.code`
- Field with path `customs.history.items[].sender.name`
- Field with path `customs.history.items[].sender.tin`
- Field with path `customs.history.items[].operation.type`
- Field with path `customs.history.items[].country.original.name`
- Field with path `customs.history.items[].country.original.code`
- Field with path `customs.history.items[].manufacturer.name`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `customs.base`
- Field with path `identifiers.vehicle.body` also fillable by `customs.base`
- Field with path `identifiers.vehicle.chassis` also fillable by `customs.base`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `customs.base`
- Field with path `identifiers_masked.vehicle.body` also fillable by `customs.base`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `customs.base`
- Field with path `tech_data.brand.name.original` also fillable by `customs.base`
- Field with path `tech_data.model.name.original` also fillable by `customs.base`
- Field with path `tech_data.engine.fuel.type` also fillable by `customs.base`
- Field with path `tech_data.engine.fuel.type_id` also fillable by `customs.base`
- Field with path `tech_data.engine.number` also fillable by `customs.base`
- Field with path `tech_data.engine.model.name` also fillable by `customs.base`
- Field with path `tech_data.engine.volume` also fillable by `customs.base`
- Field with path `tech_data.engine.power.hp` also fillable by `customs.base`
- Field with path `tech_data.engine.power.kw` also fillable by `customs.base`
- Field with path `tech_data.engine.standarts.emission.euro` also fillable by `customs.base`
- Field with path `tech_data.weight.netto` also fillable by `customs.base`
- Field with path `tech_data.weight.max` also fillable by `customs.base`
- Field with path `tech_data.body.color.type` also fillable by `customs.base`
- Field with path `tech_data.drive.type` also fillable by `customs.base`
- Field with path `tech_data.drive.type_id` also fillable by `customs.base`

## v3.143.0

### Changed

- Vehicle marks and models specs

## v3.142.0

### Changed

- Vehicle models specs

### Fixed

- Vehicle marks spec

## v3.141.0

### Added

- Source `owner.taxi.history`
- Field with path `additional_info.vehicle.owner.taxi_history.probable_taxi_driver`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.actuality.date`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].vehicle.reg_num`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].vehicle.brand_name_original`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].vehicle.model_name_original`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].full_number`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].number`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].issued`
- Field with path `additional_info.vehicle.owner.taxi_history.taxi_licenses.items[].region.code`
- Field with path `additional_info.vehicle.owner.taxi_history.probable_use.items[].reg_num`
- Field with path `additional_info.vehicle.owner.taxi_history.probable_use.items[].date`

## v3.140.0

### Added

- Field with path `ownership.history.usage.duration_iso`
- Field with path `ownership.history.usage.days`

## v3.139.0

### Changed

- Vehicle models and marks names

## v3.138.0

### Changed

- Vehicle models specs

## v3.137.0

### Changed

- Vehicle models specs

## v3.136.0

### Added

- Source `customs.fts`
- Field with path `customs.history.items[].date.event` also fillable by `customs.fts`
- Field with path `customs.history.items[].country.from.name` also fillable by `customs.fts`
- Field with path `customs.history.date.update` also fillable by `customs.fts`
- Field with path `tech_data.brand.name.original` also fillable by `customs.fts`
- Field with path `tech_data.date.update` also fillable by `customs.fts`

## v3.135.0

### Changed

- Vehicle marks and models specs

## v3.134.0

### Added

- Source `insurance.vehicle.registry`
- Field with path `accidents.insurance.items[].date.event` also fillable by `insurance.vehicle.registry`
- Field with path `accidents.insurance.items[].policy.series` also fillable by `insurance.vehicle.registry`
- Field with path `accidents.insurance.items[].policy.number` also fillable by `insurance.vehicle.registry`
- Field with path `accidents.insurance.items[].insurer.name` also fillable by `insurance.vehicle.registry`
- Field with path `accidents.insurance.items[].actuality.date` also fillable by `insurance.vehicle.registry`
- Field with path `accidents.insurance.date.update` also fillable by `insurance.vehicle.registry`

## v3.133.0

### Added

- Source `fssp.base.executive`
- Field with path `executive_procedures.items[].number`
- Field with path `executive_procedures.items[].description`
- Field with path `executive_procedures.items[].debt.amount.value`
- Field with path `executive_procedures.items[].bailiff.name`
- Field with path `executive_procedures.items[].bailiff.phone`
- Field with path `executive_procedures.items[].bailiff.department.name`
- Field with path `executive_procedures.items[].bailiff.department.address`
- Field with path `executive_procedures.items[].date.create`

## v3.132.0

### Added

- Source `insurance.registry`
- Field with path `accidents.insurance.items[].date.event` also fillable by `insurance.registry`
- Field with path `accidents.insurance.items[].policy.series` also fillable by `insurance.registry`
- Field with path `accidents.insurance.items[].policy.number` also fillable by `insurance.registry`
- Field with path `accidents.insurance.items[].insurer.name` also fillable by `insurance.registry`
- Field with path `accidents.insurance.items[].actuality.date` also fillable by `insurance.registry`
- Field with path `accidents.insurance.date.update` also fillable by `insurance.registry`

## v3.131.0

### Changed

- Vehicle marks and models specs

## v3.130.0

### Added

- Source `leasing.registry`
- Field with path `leasings.items[].contract_info.number`
- Field with path `leasings.items[].contract_info.date.event`
- Field with path `leasings.items[].contract_info.date.start`
- Field with path `leasings.items[].contract_info.date.end`
- Field with path `leasings.items[].lessors[].company.name`
- Field with path `leasings.items[].lessors[].company.type`
- Field with path `leasings.items[].lessors[].company.tin`
- Field with path `leasings.items[].lessors[].company.ogrn`
- Field with path `leasings.items[].lessees[].company.name`
- Field with path `leasings.items[].lessees[].company.type`
- Field with path `leasings.items[].lessees[].company.tin`
- Field with path `leasings.items[].lessees[].company.ogrn`
- Field with path `leasings.items[].messages[].date`
- Field with path `leasings.items[].messages[].number`
- Field with path `leasings.items[].messages[].type`
- Field with path `leasings.items[].messages[].content.description`
- Field with path `leasings.items[].messages[].content.is_subleasing`
- Field with path `leasings.items[].messages[].content.subjects[].identifier`
- Field with path `leasings.items[].messages[].content.subjects[].type`
- Field with path `leasings.items[].messages[].content.subjects[].description`
- Field with path `leasings.items[].in_leasing`

### Changed

- Field with path `leasings.items[].tin` also fillable by `leasing.registry`
- Field with path `leasings.items[].company.name` also fillable by `leasing.registry`
- Field with path `leasings.items[].lessor.company.name` also fillable by `leasing.registry`
- Field with path `leasings.items[].date.event` also fillable by `leasing.registry`
- Field with path `leasings.used_in_leasing` also fillable by `leasing.registry`
- Field with path `leasings.date.update` also fillable by `leasing.registry`

## v3.129.0

### Changed

- Vehicle marks and models specs

## v3.128.0

### Added

- Field with path `fines.items[].vendor.code`
- Field with path `fines.items[].location.coordinates`

## v3.127.0

### Added

- Source `hl.taxi`
- Field with path `taxi_analytics.probable_use.is_used` fillable by `hl.taxi`

## v3.126.0

### Changed

- Field with path `fines.items[].vendor.type` also fillable by `fines.base`
- Field with path `fines.items[].payer.name` also fillable by `fines.base`
- Field with path `fines.items[].payer.identifier.type` also fillable by `fines.base`
- Field with path `fines.items[].payer.identifier.number` also fillable by `fines.base`
- Field with path `fines.items[].fssp.enforcement_proceeding.number` also fillable by `fines.base`
- Field with path `fines.items[].fssp.enforcement_proceeding.contact` also fillable by `fines.base`

## v3.125.0

### Added

- Field with path `insurance.osago.items[].policy_replaced[].series`
- Field with path `insurance.osago.items[].policy_replaced[].number`

### Removed

- Field with path `insurance.osago.items[].policy_replaced.series`
- Field with path `insurance.osago.items[].policy_replaced.number`

## v3.124.0

### Added

- Field with path `insurance.osago.items[].date.cancel`
- Field with path `insurance.osago.items[].policy_replaced.series`
- Field with path `insurance.osago.items[].policy_replaced.number`
- Field with path `insurance.osago.items[].policy_replacement.series`
- Field with path `insurance.osago.items[].policy_replacement.number`

## v3.123.0

### Added

- Vehicle marks and models specs

## v3.122.0

### Changed

- Field with path `registration_actions.items[].usage_allowed` also fillable by `base.basalt`

## v3.121.0

### Fixed

- Field with path `tech_data.date.update` also fillable by `base.basalt`
- Field with path `identifiers.vehicle.chassis` also fillable by `base.basalt`
- Field with path `customs.history.date.update` also fillable by `base.basalt`
- Field with path `ownership.history.date.update` also fillable by `base.basalt`
- Field with path `registration_actions.date.update` also fillable by `base.basalt`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.date.update` also fillable by `base.basalt`

## v3.120.0

### Added

- Source `base.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.contact`
- Field with path `customs.history.items[].utilization_tax.status`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `base.basalt`
- Field with path `identifiers.vehicle.reg_num` also fillable by `base.basalt`
- Field with path `identifiers.vehicle.pts` also fillable by `base.basalt`
- Field with path `identifiers.vehicle.body` also fillable by `base.basalt`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `base.basalt`
- Field with path `identifiers_masked.vehicle.reg_num` also fillable by `base.basalt`
- Field with path `identifiers_masked.vehicle.pts` also fillable by `base.basalt`
- Field with path `identifiers_masked.vehicle.body` also fillable by `base.basalt`
- Field with path `tech_data.manufacturer.name` also fillable by `base.basalt`
- Field with path `tech_data.brand.name.original` also fillable by `base.basalt`
- Field with path `tech_data.model.name.original` also fillable by `base.basalt`
- Field with path `tech_data.type.name` also fillable by `base.basalt`
- Field with path `tech_data.type.type_id` also fillable by `base.basalt`
- Field with path `tech_data.type.code` also fillable by `base.basalt`
- Field with path `tech_data.body.color.name` also fillable by `base.basalt`
- Field with path `tech_data.year` also fillable by `base.basalt`
- Field with path `tech_data.engine.fuel.type` also fillable by `base.basalt`
- Field with path `tech_data.engine.fuel.type_id` also fillable by `base.basalt`
- Field with path `tech_data.engine.number` also fillable by `base.basalt`
- Field with path `tech_data.engine.model.name` also fillable by `base.basalt`
- Field with path `tech_data.engine.volume` also fillable by `base.basalt`
- Field with path `tech_data.engine.power.hp` also fillable by `base.basalt`
- Field with path `tech_data.engine.power.kw` also fillable by `base.basalt`
- Field with path `tech_data.engine.standarts.emission.euro` also fillable by `base.basalt`
- Field with path `tech_data.weight.netto` also fillable by `base.basalt`
- Field with path `tech_data.weight.max` also fillable by `base.basalt`
- Field with path `tech_data.transmission.type` also fillable by `base.basalt`
- Field with path `tech_data.transmission.type_id` also fillable by `base.basalt`
- Field with path `tech_data.drive.type` also fillable by `base.basalt`
- Field with path `tech_data.drive.type_id` also fillable by `base.basalt`
- Field with path `tech_data.wheel.position` also fillable by `base.basalt`
- Field with path `tech_data.wheel.position_id` also fillable by `base.basalt`
- Field with path `additional_info.vehicle.category.code` also fillable by `base.basalt`
- Field with path `additional_info.vehicle.category.description` also fillable by `base.basalt`
- Field with path `additional_info.vehicle.passport.number` also fillable by `base.basalt`
- Field with path `additional_info.vehicle.techreglament_category.code` also fillable by `base.basalt`
- Field with path `additional_info.vehicle.techreglament_category.description` also fillable by `base.basalt`
- Field with path `ownership.history.items[].date.start` also fillable by `base.basalt`
- Field with path `ownership.history.items[].date.end` also fillable by `base.basalt`
- Field with path `ownership.history.items[].owner.type` also fillable by `base.basalt`
- Field with path `ownership.history.items[].last_operation.code` also fillable by `base.basalt`
- Field with path `ownership.history.items[].last_operation.description` also fillable by `base.basalt`
- Field with path `registration_actions.items[].date.start` also fillable by `base.basalt`
- Field with path `registration_actions.items[].identifiers.pts` also fillable by `base.basalt`
- Field with path `registration_actions.items[].reg_num` also fillable by `base.basalt`
- Field with path `registration_actions.items[].type` also fillable by `base.basalt`
- Field with path `registration_actions.items[].code` also fillable by `base.basalt`
- Field with path `registration_actions.items[].actuality.date` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].date.added` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].initiator.name` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].initiator.region.name` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.type` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.reason` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.number` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].restrict.executive_procedure` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.items[].actuality.date` also fillable by `base.basalt`
- Field with path `restrictions.registration_actions.has_restrictions` also fillable by `base.basalt`
- Field with path `customs.history.items[].date.event` also fillable by `base.basalt`
- Field with path `customs.history.items[].document.number` also fillable by `base.basalt`
- Field with path `customs.history.items[].org.name` also fillable by `base.basalt`
- Field with path `customs.history.items[].country.from.name` also fillable by `base.basalt`

## v3.119.0

### Changed

- Extended enum with `M1G`, `M2G`, `M3G`, `N1G`, `N2G` и `N3G` values for field `additional_info.vehicle.techreglament_category.code` in `./reports/default/json-schema.json`

## v3.118.0

### Changed

- Field with path `tech_data.engine.standarts.emission.euro` also fillable by `base` and `base.ext`

## v3.117.0

### Changed

- Field with path `tech_data.transmission.type` also fillable by `base` and `base.ext`
- Field with path `tech_data.transmission.type_id` also fillable by `base` and `base.ext`
- Field with path `additional_info.vehicle.techreglament_category.code` also fillable by `base` and `base.ext`
- Field with path `additional_info.vehicle.techreglament_category.description` also fillable by `base` and `base.ext`

## v3.116.0

### Added

- Source `gibdd.history.registry`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `gibdd.history.registry`
- Field with path `identifiers.vehicle.reg_num` also fillable by `gibdd.history.registry`
- Field with path `identifiers.vehicle.sts` also fillable by `gibdd.history.registry`
- Field with path `identifiers.vehicle.pts` also fillable by `gibdd.history.registry`
- Field with path `identifiers.vehicle.body` also fillable by `gibdd.history.registry`
- Field with path `identifiers.vehicle.chassis` also fillable by `gibdd.history.registry`
- Field with path `identifiers.manufacture.vin` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.reg_num` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.sts` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.pts` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.body` also fillable by `gibdd.history.registry`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.fuel.type` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.fuel.type_id` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.number` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.model.name` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.volume` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.power.hp` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.power.kw` also fillable by `gibdd.history.registry`
- Field with path `tech_data.body.color.name` also fillable by `gibdd.history.registry`
- Field with path `tech_data.engine.standarts.emission.euro` also fillable by `gibdd.history.registry`
- Field with path `tech_data.brand.name.original` also fillable by `gibdd.history.registry`
- Field with path `tech_data.type.code` also fillable by `gibdd.history.registry`
- Field with path `tech_data.type.name` also fillable by `gibdd.history.registry`
- Field with path `tech_data.type.type_id` also fillable by `gibdd.history.registry`
- Field with path `tech_data.year` also fillable by `gibdd.history.registry`
- Field with path `tech_data.wheel.position` also fillable by `gibdd.history.registry`
- Field with path `tech_data.wheel.position_id` also fillable by `gibdd.history.registry`
- Field with path `tech_data.wheel.position_code` also fillable by `gibdd.history.registry`
- Field with path `tech_data.drive.type` also fillable by `gibdd.history.registry`
- Field with path `tech_data.drive.type_id` also fillable by `gibdd.history.registry`
- Field with path `tech_data.transmission.type` also fillable by `gibdd.history.registry`
- Field with path `tech_data.transmission.type_id` also fillable by `gibdd.history.registry`
- Field with path `tech_data.date.update` also fillable by `gibdd.history.registry`
- Field with path `additional_info.vehicle.category.code` also fillable by `gibdd.history.registry`
- Field with path `additional_info.vehicle.category.description` also fillable by `gibdd.history.registry`
- Field with path `additional_info.vehicle.passport.org.name` also fillable by `gibdd.history.registry`
- Field with path `additional_info.vehicle.passport.number` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].code` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].type` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].date.start` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].date.end` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].reg_num` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].identifiers.pts` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].identifiers.sts` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].owner.type` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].usage_allowed` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.items[].actuality.date` also fillable by `gibdd.history.registry`
- Field with path `registration_actions.date.update` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.items[].date.start` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.items[].date.end` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.items[].owner.type1` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.items[].last_operation.code` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.items[].last_operation.description` also fillable by `gibdd.history.registry`
- Field with path `ownership.history.date.update` also fillable by `gibdd.history.registry`

## v3.115.0

### Added

- Source `driver.mileages`
- Field with path `additional_info.driver.mileages.average_annual.value`
- Field with path `additional_info.driver.mileages.average_annual.is_calculated`
- Field with path `additional_info.driver.mileages.average_annual.calculation_options.period.start`
- Field with path `additional_info.driver.mileages.average_annual.calculation_options.period.end`
- Field with path `additional_info.driver.mileages.average_annual.calculation_options.vehicle.count`
- Field with path `additional_info.driver.mileages.average_annual.calculation_options.mileages.count`

## v3.114.0

### Added

- Source `eaisto.basalt`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `eaisto.basalt`
- Field with path `identifiers.vehicle.reg_num` also fillable by `eaisto.basalt`
- Field with path `identifiers.vehicle.body` also fillable by `eaisto.basalt`
- Field with path `identifiers.vehicle.chassis` also fillable by `eaisto.basalt`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `eaisto.basalt`
- Field with path `identifiers_masked.vehicle.reg_num` also fillable by `eaisto.basalt`
- Field with path `identifiers_masked.vehicle.body` also fillable by `eaisto.basalt`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].date.to` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].date.from` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].doc.type` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].doc.number` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].reg_num` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.items[].actuality.date` also fillable by `eaisto.basalt`
- Field with path `diagnostic_cards.date.update` also fillable by `eaisto.basalt`
- Field with path `mileages.items[].date.event` also fillable by `eaisto.basalt`
- Field with path `mileages.items[].mileage` also fillable by `eaisto.basalt`
- Field with path `mileages.items[].actuality.date` also fillable by `eaisto.basalt`
- Extend enum with `eaisto.basalt` value for field `mileages.items[].filled_by.source` in `./reports/default/json-schema.json`

## v3.113.0

### Added

- Source `fines.registry`
- Field with path `fines.items[].vendor.type`
- Field with path `fines.items[].payer.name`
- Field with path `fines.items[].payer.identifier.type`
- Field with path `fines.items[].payer.identifier.number`
- Field with path `fines.items[].fssp.enforcement_proceeding.number`
- Field with path `fines.items[].fssp.enforcement_proceeding.contact`

### Changed

- Field with path `fines.items[].uin` also fillable by `fines.registry`
- Field with path `fines.items[].description` also fillable by `fines.registry`
- Field with path `fines.items[].date.event` also fillable by `fines.registry`
- Field with path `fines.items[].vendor.name` also fillable by `fines.registry`
- Field with path `fines.items[].amount.total` also fillable by `fines.registry`
- Field with path `fines.items[].article.code` also fillable by `fines.registry`
- Field with path `fines.items[].article.description` also fillable by `fines.registry`
- Field with path `fines.items[].discount.percent` also fillable by `fines.registry`
- Field with path `fines.items[].discount.date.end` also fillable by `fines.registry`
- Field with path `fines.items[].is_paid` also fillable by `fines.registry`
- Field with path `fines.items[].need_payment` also fillable by `fines.registry`
- Field with path `fines.items[].wire.user.name` also fillable by `fines.registry`
- Field with path `fines.items[].wire.user.tin` also fillable by `fines.registry`
- Field with path `fines.items[].wire.user.kpp` also fillable by `fines.registry`
- Field with path `fines.items[].wire.bank.name` also fillable by `fines.registry`
- Field with path `fines.items[].wire.bank.bik` also fillable by `fines.registry`
- Field with path `fines.items[].wire.bank.account.number` also fillable by `fines.registry`
- Field with path `fines.items[].wire.payment.purpose` also fillable by `fines.registry`
- Field with path `fines.items[].wire.kbk` also fillable by `fines.registry`
- Field with path `fines.items[].wire.okato` also fillable by `fines.registry`
- Field with path `fines.has_fines` also fillable by `fines.registry`
- Field with path `fines.items[].location.raw` also fillable by `fines.registry`
- Field with path `fines.items[].fssp.date` also fillable by `fines.registry`
- Field with path `fines.items[].fssp.is_proceed` also fillable by `fines.registry`
- Field with path `fines.date.update` also fillable by `fines.registry`

## v3.112.0

### Changed

- Description for a field with path `accidents.insurance.date.update` in `./fields/default/fields_list.json`
- Description for a field with path `accidents.insurance.items[].date.event` in `./fields/default/fields_list.json`
- Description for a field with path `accidents.insurance.items[].insurer.name` in `./fields/default/fields_list.json`
- Description for a field with path `accidents.insurance.items[].policy.series` in `./fields/default/fields_list.json`
- Description for a field with path `accidents.insurance.items[].policy.number` in `./fields/default/fields_list.json`
- Description for a field with path `accidents.insurance.items[].actuality.date` in `./fields/default/fields_list.json`

## v3.111.0

### Added

- Source `insurance.dtp.basalt`

### Changed

- Field with path `accidents.insurance.date.update` also fillable by `insurance.dtp.basalt`
- Field with path `accidents.insurance.items[].date.event` also fillable by `insurance.dtp.basalt`
- Field with path `accidents.insurance.items[].insurer.name` also fillable by `insurance.dtp.basalt`
- Field with path `accidents.insurance.items[].policy.series` also fillable by `insurance.dtp.basalt`
- Field with path `accidents.insurance.items[].policy.number` also fillable by `insurance.dtp.basalt`
- Field with path `accidents.insurance.items[].actuality.date` also fillable by `insurance.dtp.basalt`

## v3.110.0

### Changed

- Updated vehicles marks and models specs

## v3.109.0

### Added

- Field with path `restrictions.registration_actions.items[].restrict.executive_procedure`

## v3.108.0

### Changed

- Field with path `mileages.items[].mileage` also fillable by `repairs.history`
- Field with path `mileages.items[].date.event` also fillable by `repairs.history`
- Field with path `mileages.items[].actuality.date` also fillable by `repairs.history`

## v3.107.0

### Added

- Source `eaisto.registry`
- Field with path `diagnostic_cards.items[].actuality.date`
- Field with path `additional_info.vehicle.techreglament_category.code`
- Field with path `additional_info.vehicle.techreglament_category.description`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `eaisto.registry`
- Field with path `identifiers.vehicle.body` also fillable by `eaisto.registry`
- Field with path `identifiers.vehicle.chassis` also fillable by `eaisto.registry`
- Field with path `identifiers.vehicle.reg_num` also fillable by `eaisto.registry`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `eaisto.registry`
- Field with path `identifiers_masked.vehicle.body` also fillable by `eaisto.registry`
- Field with path `identifiers_masked.vehicle.reg_num` also fillable by `eaisto.registry`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `eaisto.registry`
- Field with path `tech_data.year` also fillable by `eaisto.registry`
- Field with path `tech_data.date.update` also fillable by `eaisto.registry`
- Field with path `tech_data.brand.name.original` also fillable by `eaisto.registry`
- Field with path `tech_data.model.name.original` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.date.update` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].reg_num` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].date.to` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].doc.type` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].date.from` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].doc.serial` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].doc.number` also fillable by `eaisto.registry`
- Field with path `diagnostic_cards.items[].inspection.place` also fillable by `eaisto.registry`
- Field with path `mileages.items[].mileage` also fillable by `eaisto.registry`
- Field with path `mileages.items[].date.event` also fillable by `eaisto.registry`
- Field with path `mileages.items[].actuality.date` also fillable by `eaisto.registry`

## v3.106.0

### Added

- Source `gibdd.driver.registry`
- Field with path `driver_licenses.date.update`
- Field with path `driver_licenses.has_deprivations`
- Field with path `driver_licenses.items[].number`
- Field with path `driver_licenses.items[].status`
- Field with path `driver_licenses.items[].date.end`
- Field with path `driver_licenses.items[].date.start`
- Field with path `driver_licenses.items[].categories[]`
- Field with path `driver_licenses.items[].actuality.date`
- Field with path `driver_licenses.items[].operation.code`
- Field with path `driver_licenses.items[].operation.description`
- Field with path `driver_licenses.items[].experience.year_start`
- Field with path `driver_licenses.items[].deprivations[].date.end`
- Field with path `driver_licenses.items[].deprivations[].date.start`
- Field with path `driver_licenses.items[].deprivations[].state.code`
- Field with path `driver_licenses.items[].deprivations[].offense.place`
- Field with path `driver_licenses.items[].deprivations[].offense.decision`
- Field with path `driver_licenses.items[].deprivations[].state.description`
- Field with path `driver_licenses.items[].deprivations[].registration_place`

## v3.105.0

### Added

- Source `gibdd.wanted.registry`
- Field with path `stealings.items[].entry`
- Field with path `stealings.items[].vehicle.vin`
- Field with path `stealings.items[].vehicle.body`
- Field with path `stealings.items[].vehicle.year`
- Field with path `stealings.items[].actuality.date`
- Field with path `stealings.items[].vehicle.brand.name`

### Changed

- Field with path `stealings.is_wanted` also fillable by `gibdd.wanted.registry`
- Field with path `stealings.date.update` also fillable by `gibdd.wanted.registry`
- Field with path `stealings.items[].geo.region` also fillable by `gibdd.wanted.registry`
- Field with path `stealings.items[].date.stealing` also fillable by `gibdd.wanted.registry`

## v3.104.0

### Changed

- Field with path `identifiers.vehicle.reg_num` not fillable by `gibdd.eaisto` anymore
- Field with path `identifiers_masked.vehicle.reg_num` not fillable by `gibdd.eaisto` anymore

## v3.103.0

### Changed

- Updated vehicles marks and models specs

## v3.102.0

### Added

- Source `vehicle.price`
- Field with path `market_prices.appraisal.amount.max`
- Field with path `market_prices.appraisal.amount.min`
- Field with path `market_prices.appraisal.amount.optimal`
- Field with path `market_prices.appraisal.reasons.used_in_taxi`
- Field with path `market_prices.appraisal.reasons.accidents.count`
- Field with path `market_prices.appraisal.reasons.ownerships.count`
- Field with path `market_prices.appraisal.date.update`

## v3.101.0

### Changed

- Source `references.transdekra` marked as disabled

## v3.100.0

### Added

- Source `gibdd.stat.registry`
- Field with path `accidents.statistics.date.update`
- Field with path `accidents.statistics.items[].number`
- Field with path `accidents.statistics.items[].date`
- Field with path `accidents.statistics.items[].type`
- Field with path `accidents.statistics.items[].car_in_accident`
- Field with path `accidents.statistics.items[].causers[].identifier`
- Field with path `accidents.statistics.items[].people_in_accident`
- Field with path `accidents.statistics.items[].geo`
- Field with path `accidents.statistics.items[].participants.vehicles[].vin`
- Field with path `accidents.statistics.items[].participants.vehicles[].body`
- Field with path `accidents.statistics.items[].participants.vehicles[].chassis`
- Field with path `accidents.statistics.items[].participants.vehicles[].brand.name`
- Field with path `accidents.statistics.items[].participants.vehicles[].model.name`
- Field with path `accidents.statistics.items[].participants.vehicles[].year`
- Field with path `accidents.statistics.items[].participants.vehicles[].category`
- Field with path `accidents.statistics.items[].participants.vehicles[].color`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.gender`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.offense.main`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.offense.addition`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.drive_experience`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.damage`
- Field with path `accidents.statistics.items[].participants.vehicles[].driver.used_seat_belt`
- Field with path `accidents.statistics.items[].participants.vehicles[].passengers[].gender`
- Field with path `accidents.statistics.items[].participants.vehicles[].passengers[].damage`
- Field with path `accidents.statistics.items[].participants.vehicles[].passengers[].used_seat_belt`
- Field with path `accidents.statistics.items[].participants.pedestrians[].gender`
- Field with path `accidents.statistics.items[].participants.pedestrians[].offense.main`
- Field with path `accidents.statistics.items[].participants.pedestrians[].offense.addition`
- Field with path `accidents.statistics.items[].participants.pedestrians[].damage`

## v3.99.0

### Changed

- Field with path `insurance.osago.items[].owner.tin` also fillable by `osago.registry`
- Field with path `insurance.osago.items[].number` also fillable by `osago.registry`

## v3.98.0

### Changed

- Sources `ramiosago.base.ext`, `ramiosago.base`, `rsaosago.base.ext`, `gibdd.diagnostic.cards` marked as disabled

## v3.97.0

### Added

- Source `osago.registry`
- Field with path `insurance.osago.items[].actuality_date`
- Field with path `insurance.osago.items[].vehicle.model.category`

## v3.96.0

### Changed

- Field with path `tech_data.model.name.original` not fillable by `base.registry` and `base.registry.retry` anymore

## v3.95.0

### Changed

- Updated vehicles marks and models specs

## v3.94.1

### Fixed

- Value `МИНИВЭН` in enum `service_history.items[].vehicle.body.type`

## v3.94.0

### Added

- Source `base.registry`
- Source `base.registry.retry`
- Field with path `identifiers.vehicle.vin` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers.vehicle.body` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers.vehicle.reg_num` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers.vehicle.chassis` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers_masked.vehicle.body` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `base.registry`, `base.registry.retry`
- Field with path `identifiers_masked.vehicle.reg_num` also fillable by `base.registry`, `base.registry.retry`
- Field with path `tech_data.weight.max` also fillable by `base.registry`, `base.registry.retry`
- Field with path `tech_data.engine.power.hp` also fillable by `base.registry`, `base.registry.retry`
- Field with path `tech_data.engine.power.kw` also fillable by `base.registry`, `base.registry.retry`
- Field with path `tech_data.brand.name.original` also fillable by `base.registry`, `base.registry.retry`
- Field with path `tech_data.model.name.original` also fillable by `base.registry`, `base.registry.retry`
- Field with path `additional_info.vehicle.category.code` also fillable by `base.registry`, `base.registry.retry`
- Field with path `additional_info.vehicle.category.description` also fillable by `base.registry`, `base.registry.retry`

## v3.93.0

### Added

- Field with path `accidents.history[].other_participants[].geo`
- Field with path `accidents.history[].other_participants[].type`
- Field with path `accidents.history[].other_participants[].state`
- Field with path `accidents.history[].other_participants[].number`
- Field with path `accidents.history[].other_participants[].vehicle.year`
- Field with path `accidents.history[].other_participants[].damage.codes`
- Field with path `accidents.history[].other_participants[].accident.date`
- Field with path `accidents.history[].other_participants[].damage.points`
- Field with path `accidents.history[].other_participants[].vehicle.model.name`
- Field with path `accidents.history[].other_participants[].vehicle.brand.name`
- Field with path `accidents.history[].other_participants[].vehicle.identifiers.vin`
- Field with path `accidents.history[].other_participants[].vehicle.identifiers.body`
- Field with path `accidents.history[].other_participants[].vehicle.identifiers.chassis`

## v3.92.0

### Added

- Source `rsaosago.base`
- Fields with path `insurance.osago.items[].date.periods[].start`
- Fields with path `insurance.osago.items[].date.periods[].end`
- Fields with path `insurance.osago.*` also fillable by `rsaosago.base`

## v3.91.0

### Added

- Field with path `accidents.insurance.date.update`

## v3.90.0

### Added

- Field with path `tech_data.type.code`
- Field with path `tech_data.wheel.position_code`
- Field with path `additional_info.vehicle.exported`

## v3.89.0

### Added

- Source `rsaosago.base.history`
- Fields with path `insurance.osago.*` also fillable by `rsaosago.base.history`

## v3.88.0

### Added

- Field with path `pledges.items[].pledge_managers[].*`

## v3.87.0

### Removed

- Source `rsaosago.base.alt`

## v3.86.0

### Added

- Field with path `fines.items[].fssp.date`
- Field with path `fines.items[].fssp.is_proceed`

## v3.85.0

### Added

- Source `rsaosago.base.alt`
- Field with path `insurance.osago.items[].date.created`

### Changed

- Field with path `insurance.osago.*` also fillable by `rsaosago.base.alt`
- Field with path `insurance.osago.items[].date.created` also fillable by `rsaosago.base.ext`

## v3.84.0

### Added

- Source `arbitration.history`
- Field with path `arbitration.items[].url`
- Field with path `arbitration.items[].type`
- Field with path `arbitration.items[].number`
- Field with path `arbitration.items[].court.name`
- Field with path `arbitration.items[].description`
- Field with path `arbitration.items[].date.registration`

## v3.83.0

### Added

- Source `insurance.dtp`
- Field with path `accidents.insurance.items[].insurer.name` fillable by `insurance.dtp`
- Field with path `accidents.insurance.items[].policy.series` fillable by `insurance.dtp`
- Field with path `accidents.insurance.items[].policy.number` fillable by `insurance.dtp`
- Field with path `accidents.insurance.items[].actuality.date` fillable by `insurance.dtp`

### Changed

- Field with path `accidents.insurance.items[].date.event` fillable by `insurance.dtp`

### Removed

- Field with path `accidents.insurance.items[].insurer.type`
- Field with path `accidents.insurance.items[].accident.description`
- Field with path `accidents.insurance.items[].damage.raw`

## v3.82.0

### Removed

- Source `base.moscow`, `base.taxi`, `base.tech`, `carfax.check`, `carprice`, `tech.ext`, `tech.base`, `ramiosago.alt`, `ramiosago.alt.ext`, `pledge.fnp`, `references.tecdoc`, `calc.osago`, `carfax.ext`

## v3.81.1

### Fixed

- Extended enum with `service.history.wilgood` value for field `mileages.items[].filled_by.source` in `./reports/default/json-schema.json`

## v3.81.0

### Added

- Source `service.history.wilgood`

### Changed

- Field with path `service_history.items[].vehicle.identifiers.vin` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].vehicle.brand.name` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].vehicle.model.name` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].vehicle.year` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].vehicle.equipment.type` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].vehicle.mileage` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].geo` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].dealer.branch.name` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].date.end` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].service.recommendations` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].service.spare_parts` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].service.content` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].dealer.name` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].type` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].service.type` also fillable by `service.history.wilgood`
- Field with path `service_history.items[].service.is_planned` also fillable by `service.history.wilgood`
- Field with path `mileages.items[].date.event` also fillable by `service.history.wilgood`
- Field with path `mileages.items[].mileage` also fillable by `service.history.wilgood`
- Field with path `mileages.items[].actuality.date` also fillable by `service.history.wilgood`

## v3.80.0

### Added

- Source `ads.price.base`
- Field with path `market_prices.ads.*` also fillable by `ads.price.base`

## v3.79.0

### Changed

- Sources `calc.osago`, `pledge.fnp`, `tech.ext` marked as disabled

## v3.78.0

### Changed

- Extend enum with `UNKNOWN` value for fields `insurance.osago.items[].insurant.type`, `insurance.osago.items[].owner.type` in `./reports/default/json-schema.json`

## v3.77.0

### Added

- Source `service.history.filter`
- Field with path `registration_actions.items[].code`

### Changed

- Field with path `service_history.date.update` also fillable by `service.history.filter`
- Field with path `service_history.items[].type` also fillable by `service.history.filter`
- Field with path `service_history.items[].dealer.name` also fillable by `service.history.filter`
- Field with path `service_history.items[].date.end` also fillable by `service.history.filter`
- Field with path `service_history.items[].amount.value` also fillable by `service.history.filter`
- Field with path `service_history.items[].amount.currency` also fillable by `service.history.filter`
- Field with path `service_history.items[].service.type` also fillable by `service.history.filter`
- Field with path `service_history.items[].service.content` also fillable by `service.history.filter`
- Field with path `service_history.items[].service.spare_parts` also fillable by `service.history.filter`
- Field with path `service_history.items[].service.is_planned` also fillable by `service.history.filter`
- Field with path `service_history.items[].geo` also fillable by `service.history.filter`
- Field with path `service_history.items[].vehicle.brand.name` also fillable by `service.history.filter`
- Field with path `service_history.items[].vehicle.model.name` also fillable by `service.history.filter`
- Field with path `service_history.items[].vehicle.year` also fillable by `service.history.filter`
- Field with path `service_history.items[].vehicle.mileage` also fillable by `service.history.filter`
- Field with path `mileages.items[].date.event` also fillable by `service.history.filter`
- Field with path `mileages.items[].mileage` also fillable by `service.history.filter`
- Field with path `mileages.items[].actuality.date` also fillable by `service.history.filter`

## v3.76.0

### Added

- Field with path `tech_data.generations[].id`
- Field with path `tech_data.generations[].bodies[].id`
- Field with path `tech_data.generations[].bodies[].modifications[].id`

## v3.75.0

### Added

- Field with path `fines.items[].uin`
- Field with path `fines.items[].need_payment`

### Changed

- Field with path `fines.items[].location.raw` also fillable by `fines.base`

## v3.74.0

### Added

- Vehicle marks `logotype_uri` field in `./vehicle/default/marks.json`

## v3.73.0

### Added

- Field with path `insurance.osago.items[].vehicle.seats.count`
- Field with path `accidents.history.items[].damage.raw` also fillable by `gibdd.dtp`
- Field with path `accidents.history.items[].damage.raw` is not fillable by `base.moscow` source now

## v3.72.0

### Added

- Source `gibdd.diagnostic.cards`

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `gibdd.diagnostic.cards`
- Field with path `identifiers.vehicle.body` also fillable by `gibdd.diagnostic.cards`
- Field with path `identifiers.vehicle.chassis` also fillable by `gibdd.diagnostic.cards`
- Field with path `identifiers_masked.vehicle.vin` also fillable by `gibdd.diagnostic.cards`
- Field with path `identifiers_masked.vehicle.body` also fillable by `gibdd.diagnostic.cards`
- Field with path `identifiers_masked.vehicle.chassis` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.items[].date.from` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.items[].date.to` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.items[].doc.number` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.items[].doc.type` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.items[].inspection.place` also fillable by `gibdd.diagnostic.cards`
- Field with path `diagnostic_cards.date.update` also fillable by `gibdd.diagnostic.cards`
- Field with path `tech_data.brand.name.original` also fillable by `gibdd.diagnostic.cards`
- Field with path `tech_data.model.name.original` also fillable by `gibdd.diagnostic.cards`
- Field with path `tech_data.date.update` also fillable by `gibdd.diagnostic.cards`
- Field with path `mileages.items[].date.event` also fillable by `gibdd.diagnostic.cards`
- Field with path `mileages.items[].mileage` also fillable by `gibdd.diagnostic.cards`
- Field with path `mileages.items[].filled_by.source` also fillable by `gibdd.diagnostic.cards`
- Field with path `mileages.items[].actuality.date` also fillable by `gibdd.diagnostic.cards`

## v3.71.0

### Added

- Field with path `identifiers.manufacture.vin`

## v3.70.0

### Added

- Field with path `identifiers_masked.vehicle.vin`
- Field with path `identifiers_masked.vehicle.reg_num`
- Field with path `identifiers_masked.vehicle.sts`
- Field with path `identifiers_masked.vehicle.pts`
- Field with path `identifiers_masked.vehicle.body`
- Field with path `identifiers_masked.vehicle.chassis`
- Definition `vin_code_masked` in `./reports/default/json-schema.json`
- Definition `grz_code_masked` in `./reports/default/json-schema.json`
- Definition `sts_code_masked` in `./reports/default/json-schema.json`
- Definition `pts_code_masked` in `./reports/default/json-schema.json`
- Definition `body_code_masked` in `./reports/default/json-schema.json`
- Definition `chassis_code_masked` in `./reports/default/json-schema.json`

## v3.69.0

### Changed

- Updated vehicles marks and models specs

## v3.68.0

### Added

- Source `rsaosago.base.ext`

### Changed

- Field with path `insurance.osago.items[].insurer.name` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].date.start` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].date.end` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].restrictions.type` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].restrictions.drivers` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].policy.series` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].policy.number` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].policy.is_active` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].policy.expired` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].policy.status` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.is_active` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.using_type.status` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.using_type.description` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.amount.value` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.amount.currency` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.kbm` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.is_follow_to_registration` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].contract.has_trailer` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.model.name` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.identifiers.reg_num` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.identifiers.vin` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.identifiers.body` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.engine.power.hp` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].vehicle.weight.max` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].insurant.type` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].insurant.dob` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].insurant.name` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].insurant.tin` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].owner.type` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].owner.dob` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].owner.name` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].owner.tin` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.items[].geo` also fillable by `rsaosago.base.ext`
- Field with path `insurance.osago.date.update` also fillable by `rsaosago.base.ext`

## v3.67.0

### Added

- Field with path `pledges.date.update`

## v3.66.0

### Added

- Source `fssp.base`
- Field with path `additional_info.vehicle.owner.enforcement_proceedings.has_proceedings`

## v3.65.0

### Added

- Field with path `ads.history.date.update`
- Field with path `commercial_use.date.update`
- Field with path `customs.history.date.update`
- Field with path `diagnostic_cards.date.update`
- Field with path `fines.date.update`
- Field with path `gots_auctions.date.update`
- Field with path `images.photos.date.update`
- Field with path `insurance.osago.date.update`
- Field with path `leasings.date.update`
- Field with path `market_prices.ads.date.update`
- Field with path `ownership.history.date.update`
- Field with path `pledges_nbki.date.update`
- Field with path `recall_campaigns.date.update`
- Field with path `registration_actions.date.update`
- Field with path `repairs.history.date.update`
- Field with path `service_history.date.update`
- Field with path `stealings.date.update`
- Field with path `tech_data.date.update`
- Field with path `utilizations.date.update`
- Extend enum with `E` value for definition `additional_info.vehicle.category.code` in `./reports/default/json-schema.json`

## v3.64.0

### Added

- Field with path `tech_data.type.type_id`
- Field with path `tech_data.drive.type_id`
- Field with path `tech_data.wheel.position_id`
- Field with path `tech_data.engine.fuel.type_id`
- Field with path `tech_data.transmission.type_id`

## v3.63.0

### Added

- Field with path `market_prices.ads.items[].related_ads[].vehicle.body.type_id`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.drive.type_id`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.wheel.position_id`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.engine.fuel.type_id`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.transmission.type_id`

### Changed

- Extend enum with `Газовый`, `Гибридный` and `Электрический` values for definition `engine_fuel_type` in `./reports/default/json-schema.json`

## v3.62.0

### Added

- References `./vehicles/default/body_types.json`
- References `./vehicles/default/engine_types.json`
- References `./vehicles/default/transmission_types.json`
- References `./vehicles/default/driving_wheels_types.json`
- References `./vehicles/default/steering_wheel_types.json`

## v3.61.0

### Added

- Field with path `ads.history.items[].uri` in `./reports/default/json-schema.json`

## v3.60.1

### Fixed

- Data type for field with path `market_prices.ads.items[].metadata.functions[].name` in `./reports/default/json-schema.json`
- Data type for field with path `market_prices.ads.items[].metadata.functions[].description` in `./reports/default/json-schema.json`
- Data type for field with path `market_prices.ads.items[].metadata.functions[].parts[].type` in `./reports/default/json-schema.json`
- Data type for field with path `market_prices.ads.items[].metadata.functions[].parts[].description` in `./reports/default/json-schema.json`
- Data type for field with path `market_prices.ads.items[].metadata.functions[].parts[].coefficients` in `./reports/default/json-schema.json`

## v3.60.0

### Added

- Field with path `market_prices.ads.items[].mileage`
- Field with path `market_prices.ads.items[].related_ads[].date.publish`
- Field with path `market_prices.ads.items[].metadata.functions[].name`
- Field with path `market_prices.ads.items[].metadata.functions[].description`
- Field with path `market_prices.ads.items[].metadata.functions[].parts[].type`
- Field with path `market_prices.ads.items[].metadata.functions[].parts[].description`
- Field with path `market_prices.ads.items[].metadata.functions[].parts[].coefficients`
- Field with path `market_prices.ads.items[].metadata.functions[].parts[].bounds.left`
- Field with path `market_prices.ads.items[].metadata.functions[].parts[].bounds.right`

## v3.59.0

### Added

- Source `gots.history`
- Field with path `gots_auctions.items[].vehicle.mileage`
- Field with path `gots_auctions.items[].vehicle.damage.value`
- Field with path `gots_auctions.items[].vehicle.damage.descriptions[].code`
- Field with path `gots_auctions.items[].vehicle.damage.descriptions[].value`
- Field with path `gots_auctions.items[].auction.date`
- Field with path `gots_auctions.items[].auction.number`
- Field with path `gots_auctions.items[].auction.client.name`
- Field with path `gots_auctions.items[].auction.client.postal_code`
- Field with path `gots_auctions.items[].auction.client.city`
- Field with path `gots_auctions.items[].auction.client.address_line`
- Field with path `gots_auctions.items[].auction.client.phone_number`

## v3.58.0

### Added

- Field with path `insurance.osago.items[].restrictions.drivers`

## v3.57.0

### Changed

- Sources `ramiosago.alt`, `ramiosago.alt.ext` marked as disabled

## v3.56.0

### Changed

- Sources `base.tech`, `carfax.check` marked as disabled

## v3.55.0

### Added

- Source `references.oats`
- Field with path `additional_info.catalog.oats.items[].code`
- Field with path `additional_info.catalog.oats.items[].vehicle.brand.name`
- Field with path `additional_info.catalog.oats.items[].vehicle.model.name`
- Field with path `additional_info.catalog.oats.items[].vehicle.modification.name`
- Field with path `additional_info.catalog.oats.items[].vehicle.engine.model.name`
- Field with path `additional_info.catalog.oats.items[].vehicle.engine.type`
- Field with path `additional_info.catalog.oats.items[].vehicle.engine.power.hp`
- Field with path `additional_info.catalog.oats.items[].vehicle.engine.power.kw`
- Field with path `additional_info.catalog.oats.items[].vehicle.engine.volume`
- Field with path `additional_info.catalog.oats.items[].vehicle.category.name`
- Field with path `additional_info.catalog.oats.items[].vehicle.manufactured.year.start`
- Field with path `additional_info.catalog.oats.items[].vehicle.manufactured.year.end`

## v3.54.0

### Added

- Source `fines.base.ext`

### Changed

- Field with path `fines.items[].date.event` also fillable by `fines.base.ext`
- Field with path `fines.items[].article.code` also fillable by `fines.base.ext`
- Field with path `fines.items[].article.description` also fillable by `fines.base.ext`
- Field with path `fines.items[].description` also fillable by `fines.base.ext`
- Field with path `fines.items[].vendor.name` also fillable by `fines.base.ext`
- Field with path `fines.items[].amount.value` also fillable by `fines.base.ext`
- Field with path `fines.items[].amount.total` also fillable by `fines.base.ext`
- Field with path `fines.items[].discount.percent` also fillable by `fines.base.ext`
- Field with path `fines.items[].discount.date.end` also fillable by `fines.base.ext`
- Field with path `fines.items[].is_paid` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.user.name` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.user.tin` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.user.kpp` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.bank.account.number` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.bank.name` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.bank.bik` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.payment.purpose` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.kbk` also fillable by `fines.base.ext`
- Field with path `fines.items[].wire.okato` also fillable by `fines.base.ext`
- Field with path `fines.has_fines` also fillable by `fines.base.ext`
- Field with path `fines.items[].location.raw` also fillable by `fines.base.ext`
- Field with path `fines.items[].photos[].type` also fillable by `fines.base.ext`
- Field with path `fines.items[].photos[].uri` also fillable by `fines.base.ext`

## v3.53.0

### Added

- Field with path `market_prices.ads.items[].related_ads[].geo`
- Field with path `market_prices.ads.items[].related_ads[].uri`
- Field with path `market_prices.ads.items[].related_ads[].price.amount`
- Field with path `market_prices.ads.items[].related_ads[].price.currency`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.brand.name`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.model.name`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.year`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.condition`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.wheel.position`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.transmission.type`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.drive.type`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.owners.count`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.engine.power.hp`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.engine.volume`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.engine.fuel.type`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.body.type`
- Field with path `market_prices.ads.items[].related_ads[].vehicle.mileage`

## v3.52.0

### Changed

- Field with path `mileages.items[].date.event` also fillable by `service.history.fitservice` source
- Field with path `mileages.items[].mileage` also fillable by `service.history.fitservice` source
- Field with path `mileages.items[].actuality.date` also fillable by `service.history.fitservice` source
- Extend enum with `service.history.fitservice` value for field `mileages.items[].filled_by.source` in `./reports/default/json-schema.json`

## v3.51.0

### Added

- Field with path `insurance.osago.items[].policy.status`
- Field with path `insurance.osago.items[].policy.expired`
- Field with path `insurance.osago.items[].contract.is_active`
- Field with path `insurance.osago.items[].contract.using_type.status`
- Field with path `insurance.osago.items[].contract.using_type.description`
- Field with path `insurance.osago.items[].contract.amount.value`
- Field with path `insurance.osago.items[].contract.amount.currency`
- Field with path `insurance.osago.items[].contract.kbm`
- Field with path `insurance.osago.items[].contract.is_follow_to_registration"`
- Field with path `insurance.osago.items[].contract.has_trailer`
- Field with path `insurance.osago.items[].vehicle.model.name`
- Field with path `insurance.osago.items[].vehicle.identifiers.reg_num`
- Field with path `insurance.osago.items[].vehicle.identifiers.vin`
- Field with path `insurance.osago.items[].vehicle.identifiers.body`
- Field with path `insurance.osago.items[].vehicle.engine.power.hp`
- Field with path `insurance.osago.items[].vehicle.weight.max`
- Field with path `insurance.osago.items[].insurant.type`
- Field with path `insurance.osago.items[].insurant.dob`
- Field with path `insurance.osago.items[].insurant.name`
- Field with path `insurance.osago.items[].insurant.tin`
- Field with path `insurance.osago.items[].owner.type`
- Field with path `insurance.osago.items[].owner.dob`
- Field with path `insurance.osago.items[].owner.name`
- Field with path `insurance.osago.items[].owner.tin`
- Field with path `insurance.osago.items[].geo`

## v3.50.0

### Added

- Source `service.history.fitservice`

### Changed

- Field with path `service_history.items[].dealer.name` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].dealer.branch.name` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].date.end` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].amount.value` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].service.content` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].service.spare_parts` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].service.recommendations` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].geo` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].vehicle.brand.name` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].vehicle.model.name` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].vehicle.year` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].vehicle.mileage` also fillable by `service.history.fitservice`
- Field with path `service_history.items[].vehicle.identifiers.vin` also fillable by `service.history.fitservice`

## v3.49.0

### Added

- Source `mileages.registry`
- Field with path `mileages.items[].actuality.date`

### Changed

- Extend enum with `OSAGO CETOA` value for field `repairs.history.items[].task_process` in `./reports/default/json-schema.json`
- Field with path `mileages.items[].date.event` also fillable by `mileages.registry`
- Field with path `mileages.items[].mileage` also fillable by `mileages.registry`

## v3.48.0

### Added

- Source `references.tecdoc`
- Field with path `additional_info.catalog.tecdoc.items[].manufacturer_id`
- Field with path `additional_info.catalog.tecdoc.items[].model_id`
- Field with path `additional_info.catalog.tecdoc.items[].id`
- Field with path `additional_info.catalog.tecdoc.items[].name`
- Field with path `additional_info.catalog.tecdoc.items[].description`

## v3.47.0

### Added

- Source `restrictions.registry`
- Field with path `restrictions.registration_actions.date.update`
- Field with path `restrictions.registration_actions.items[].actuality.date`
- Field with path `restrictions.registration_actions_archive.date.update`
- Field with path `restrictions.registration_actions_archive.items[].date.added`
- Field with path `restrictions.registration_actions_archive.items[].date.start`
- Field with path `restrictions.registration_actions_archive.items[].date.end`
- Field with path `restrictions.registration_actions_archive.items[].vehicle.year`
- Field with path `restrictions.registration_actions_archive.items[].vehicle.model.name`
- Field with path `restrictions.registration_actions_archive.items[].initiator.name`
- Field with path `restrictions.registration_actions_archive.items[].initiator.region.name`
- Field with path `restrictions.registration_actions_archive.items[].restrict.type`
- Field with path `restrictions.registration_actions_archive.items[].restrict.reason`
- Field with path `restrictions.registration_actions_archive.items[].restrict.number`
- Field with path `restrictions.registration_actions_archive.items[].actuality.date`
- Field with path `restrictions.registration_actions_archive.has_restrictions`

### Changed

- Extend pattern with `*` for definition `engine_number` in `./reports/default/json-schema.json`

## v3.46.0

### Added

- Tests for specifications using `nodejs` and `jest` [#154]

### Changed

- Tests now located in `__tests__` directory [#164]
- `Makefile` and `docker-compose.yml` files moved to `__tests__` directory [#154]
- Info about supported SDKs added into readme file [#154]

### Removed

- **PHP SDK** - moved to [separate repository `avtocod/specs-php`](https://github.com/avtocod/specs-php). **Important notice**: If you used PHP SDK from this repository - you must add new dependency `avtocod/specs-php:~1.0` into your dependencies list! [#154]
- Issue templates for sdk bugs and feature requests [#154]

### Fixed

- Fixed data type for field with path `ads.history.items[].photos.grz` in `fields_list.json` [#154]

[#154]:https://github.com/avtocod/specs/pull/154
[#164]:https://github.com/avtocod/specs/pull/164

## v3.45.0

### Changed

- Extend pattern with `*` for definitions `vin_code` in `./reports/default/json-schema.json`
- Extend pattern with `*` for definitions `grz_code` in `./reports/default/json-schema.json`
- Extend pattern with `*` for definitions `sts_code` in `./reports/default/json-schema.json`
- Extend pattern with `*` for definitions `pts_code` in `./reports/default/json-schema.json`
- Extend pattern with `*` for definitions `body_code` in `./reports/default/json-schema.json`
- Extend pattern with `*` for definitions `chassis_code` in `./reports/default/json-schema.json`

### Fixed

- Pattern for definitions `vin_code` in `./reports/default/json-schema.json`
- Pattern for definitions `grz_code` in `./reports/default/json-schema.json`
- Pattern for definitions `sts_code` in `./reports/default/json-schema.json`
- Pattern for definitions `pts_code` in `./reports/default/json-schema.json`
- Pattern for definitions `body_code` in `./reports/default/json-schema.json`
- Pattern for definitions `chassis_code` in `./reports/default/json-schema.json`
- Pattern for definitions `tin_code` in `./reports/default/json-schema.json`
- Pattern for definitions `engine_number` in `./reports/default/json-schema.json`
- Pattern for definitions `brand_unique_id` in `./reports/default/json-schema.json`
- Pattern for definitions `model_unique_id` in `./reports/default/json-schema.json`
- Pattern for definitions `phone_number` in `./reports/default/json-schema.json`
- Pattern for definitions `datetime` in `./reports/default/json-schema.json`
- Pattern for definitions `date` in `./reports/default/json-schema.json`
- Pattern for field with path `additional_info.owner.geo.postal_code` in `./reports/default/json-schema.json`

## v3.44.0

### Added

- Field with path `ownership.history.items[].owner.company.name`
- Field with path `ownership.history.items[].owner.company.kpp`
- Field with path `ownership.history.items[].owner.company.ogrn`

## v3.43.0

### Added

- Field with path `ownership.history.items[].owner.company.tin`

## v3.42.0

### Changed

- Field with path `ownership.history.items[].date.start` also fillable by `base`, `base.ext`
- Field with path `ownership.history.items[].date.end` also fillable by `base`, `base.ext`
- Field with path `ownership.history.items[].owner.type` also fillable by `base`, `base.ext`
- Field with path `ownership.history.items[].last_operation.code` also fillable by `base`, `base.ext`, `base.alt`
- Field with path `ownership.history.items[].last_operation.description` also fillable by `base`, `base.ext`, `base.alt`

## v3.41.1

### Fixed

- Fixed typo of possible value for `commercial_use.items[].company.type`

## v3.41.0

### Added

- Source `recall.campaigns.registry`
- Field with path `recall_campaigns.items[].date`
- Field with path `recall_campaigns.items[].company.name`
- Field with path `recall_campaigns.items[].description.reason`
- Field with path `recall_campaigns.items[].description.recommendation`
- Field with path `recall_campaigns.items[].vehicle.brand`
- Field with path `recall_campaigns.items[].vehicle.model`
- Field with path `recall_campaigns.items[].news.url`
- Field with path `recall_campaigns.count`

## v3.40.1

### Fixed

- Missing field with path `commercial_use.count`

## v3.40.0

### Added

- Source `carsharing.registry`
- Field with path `commercial_use.items[].service.name`
- Field with path `commercial_use.items[].service.url`
- Field with path `commercial_use.items[].company.name`
- Field with path `commercial_use.items[].company.tin`
- Field with path `commercial_use.items[].company.type`

## v3.39.0

### Added

- New possible value `Agency` for `repairs.history.items[].repairer.type` field [#143]
- New possible value `RETRO CALCULATION` for `repairs.history.items[].task_process` field [#143]
- Additional pattern for electronic vehicle passport in `pts_code` definition [#143]
- Field with path `accidents.history.date.update`

## v3.38.0

### Added

- Source `references.rsa`
- Field with path `additional_info.catalog.rsa.items[].code.rsa`
- Field with path `additional_info.catalog.rsa.items[].code.transdekra`
- Field with path `additional_info.catalog.rsa.items[].code.vehicle`
- Field with path `additional_info.catalog.rsa.items[].relevance`
- Field with path `additional_info.catalog.rsa.items[].vehicle.type`
- Field with path `additional_info.catalog.rsa.items[].vehicle.brand.name`
- Field with path `additional_info.catalog.rsa.items[].vehicle.model.name`
- Field with path `additional_info.catalog.rsa.items[].vehicle.modifications.name`
- Field with path `additional_info.catalog.rsa.items[].vehicle.transmission.type`
- Field with path `additional_info.catalog.rsa.items[].vehicle.drive.type`
- Field with path `additional_info.catalog.rsa.items[].vehicle.engine.type`
- Field with path `additional_info.catalog.rsa.items[].vehicle.engine.power.hp`
- Field with path `additional_info.catalog.rsa.items[].vehicle.engine.volume`
- Field with path `additional_info.catalog.rsa.items[].vehicle.doors.count`
- Field with path `additional_info.catalog.rsa.items[].vehicle.seats.count`
- Field with path `additional_info.catalog.rsa.items[].vehicle.weight.max`
- Field with path `additional_info.catalog.rsa.items[].vehicle.category.code`
- Field with path `additional_info.catalog.rsa.items[].vehicle.body.type`
- Field with path `additional_info.catalog.rsa.items[].vehicle.manufactured.year.start`
- Field with path `additional_info.catalog.rsa.items[].vehicle.manufactured.year.end`

## v3.37.0

### Added

- Source `ramiosago.alt`
- Source `ramiosago.alt.ext`

### Changed

- Field with path `insurance.osago.items[].policy.series` also fillable by `ramiosago.alt`, `ramiosago.alt.ext` sources
- Field with path `insurance.osago.items[].policy.number` also fillable by `ramiosago.alt`, `ramiosago.alt.ext` sources
- Field with path `insurance.osago.items[].insurer.name` also fillable by `ramiosago.alt`, `ramiosago.alt.ext` sources
- Field with path `insurance.osago.items[].restrictions.type` also fillable by `ramiosago.alt`, `ramiosago.alt.ext` sources
- Field with path `insurance.osago.items[].date.start` also fillable by `ramiosago.alt.ext` source
- Field with path `insurance.osago.items[].date.end` also fillable by `ramiosago.alt.ext` source
- Field with path `insurance.osago.items[].policy.is_active` also fillable by `ramiosago.alt.ext` source

## v3.36.0

### Changed

- Source `carprice` marked as disabled

## v3.35.0

### Changed

- Field with path `mileages.items[].date.event` also fillable by `images.archive` source
- Field with path `mileages.items[].mileage` also fillable by `images.archive` source
- Field with path `mileages.items[].date.event` also fillable by `customs.base` source
- Field with path `mileages.items[].mileage` also fillable by `customs.base` source
- Disabled source with name `base.moscow`

## v3.34.0

### Changed

- Field with path `ads.history.items[].photos.board` also fillable by `images.archive` source
- Field with path `ads.history.items[].photos.grz` also fillable by `images.archive` source
- Field with path `images.photos.items[].vehicle.brand.name` is not fillable by `images.archive` source now
- Field with path `images.photos.items[].vehicle.model.name` is not fillable by `images.archive` source now

## v3.33.0

### Added

- Field with path `taxi.history.items[].date.cancel`

## v3.32.0

### Added

- Field with path `accidents.history.items[].participants.total`

## v3.31.0

### Added

- Source `fines.madiampp`
- Field with path `fines.items[].location.raw`

### Changed

- Field with path `fines.items[].date.event` also fillable by `fines.madiampp` source
- Field with path `fines.items[].article.code` also fillable by `fines.madiampp` source
- Field with path `fines.items[].article.description` also fillable by `fines.madiampp` source
- Field with path `fines.items[].description` also fillable by `fines.madiampp` source
- Field with path `fines.items[].amount.total` also fillable by `fines.madiampp` source
- Field with path `fines.items[].discount.percent` also fillable by `fines.madiampp` source
- Field with path `fines.items[].discount.date.end` also fillable by `fines.madiampp` source
- Field with path `fines.items[].is_paid` also fillable by `fines.madiampp` source
- Field with path `fines.has_fines` also fillable by `fines.madiampp` source

## v3.30.0

### Changed

- CI completely moved from "Travis CI" to "Github Actions" _(travis builds disabled)_
- **PHP SDK** maximal `illuminate/*` package versions now is `7.*`
- **PHP SDK** minimal required PHP version now is `7.2`
- **PHP SDK** minimal required `phpunit/phpunit` version now is `~7.5`
- **PHP SDK** minimal required `illuminate/*` package versions now is `^5.6`
- **PHP SDK** Tests was updated. Now it's not using deprecated `PHPUnit` assertions

## v3.29.0

### Added

- Field with path `tech_data.generations[].name`
- Field with path `tech_data.generations[].is_restyling`
- Field with path `tech_data.generations[].years.start`
- Field with path `tech_data.generations[].years.end`
- Field with path `tech_data.generations[].bodies[].type`
- Field with path `tech_data.generations[].bodies[].modifications[].name`
- Field with path `tech_data.generations[].bodies[].modifications[].engine.fuel.type`
- Field with path `tech_data.generations[].bodies[].modifications[].engine.power.hp`
- Field with path `tech_data.generations[].bodies[].modifications[].engine.volume`
- Field with path `tech_data.generations[].bodies[].modifications[].transmission.type`
- Field with path `tech_data.generations[].bodies[].modifications[].drive.type`

## v3.28.0

### Added

- Source `images.archive`

### Changed

- Field with path `images.photos.items[].uri` also fillable by `images.archive` source
- Field with path `images.photos.items[].date.issued` also fillable by `images.archive` source
- Field with path `images.photos.items[].vehicle.model.name` also fillable by `images.archive` source
- Field with path `images.photos.items[].vehicle.brand.name` also fillable by `images.archive` source
- Field with path `ads.history.items[].geo` also fillable by `images.archive` source
- Field with path `ads.history.items[].text` also fillable by `images.archive` source
- Field with path `ads.history.items[].date.publish` also fillable by `images.archive` source
- Field with path `ads.history.items[].price.value` also fillable by `images.archive` source
- Field with path `ads.history.items[].photos.local` also fillable by `images.archive` source
- Field with path `ads.history.items[].vehicle.year` also fillable by `images.archive` source
- Field with path `ads.history.items[].vehicle.mileage` also fillable by `images.archive` source
- Field with path `ads.history.items[].vehicle.model.name` also fillable by `images.archive` source
- Field with path `ads.history.items[].vehicle.brand.name` also fillable by `images.archive` source
- Field with path `ads.history.items[].vehicle.identifiers.vin` also fillable by `images.archive` source

## v3.27.0

### Added

- Example for `repairs` block with `Bodyshop` values for `repairs.history.items[].repairer.type`
- Possible value `Bodyshop` for a field with path `repairs.history.items[].repairer.type`

### Changed

- Description for a field with path `repairs.history.items[].repairer.type` in `./fields/default/fields_list.json`

## v3.26.1

### Fixed

- Fix description for a field with path `registration_actions.items[].attributes` in `./fields/default/fields_list.json` [#127]
- Fix description for a field with path `registration_actions.items[].usage_allowed` in `./fields/default/fields_list.json` [#127]
- Fix description for a field with path `registration_actions.has_annulment` in `./reports/default/json-schema.json` [#127]
- Fix description for a field with path `ownership.history.items[].last_operation.code` in `./reports/default/json-schema.json` [#127]
- Fix description for a field with path `ownership.history.items[].last_operation.description` in `./reports/default/json-schema.json` [#127]
- Fix description for a field with path `tech_data.engine.standarts.emission.euro` in `./reports/default/json-schema.json` [#127]
- Fix description for a field with path `additional_info.vehicle.segment.euro.code` in `./reports/default/json-schema.json` [#127]
- Fix description for a field with path `additional_info.vehicle.segment.euro.description` in `./reports/default/json-schema.json` [#127]

[#127]:https://github.com/avtocod/specs/issues/127

## v3.26.0

### Added

- Field with path `taxi.history.items[].date.actual` [#125]

[#125]:https://github.com/avtocod/specs/issues/125

## v3.25.1

### Added

- Example for `pledges` block with `REFUSE` values for `pledges.items[].pledgors[].name`, `pledges.items[].pledgees[].name`

### Fixed

- Replaced `oneOf` keyword with `anyOf` for `pledges.items[].pledgors[].name`, `pledges.items[].pledgees[].name` in `./reports/default/json-schema.json`

## v3.25.0

### Added

- References value `REFUSE` in `pledges.items[].pledgors[].name` [#122]
- References value `REFUSE` in `pledges.items[].pledgees[].name` [#122]

[#122]:https://github.com/avtocod/specs/issues/122

## v3.24.0

### Changed

- Field with path `identifiers.vehicle.pts` also fillable by `base` source [#121]
- Field with path `tech_data.engine.number` also fillable by `base` source [#121]
- Field with path `tech_data.engine.model.name` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.sts.date.receive` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.passport.date.receive` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.passport.has_dublicate` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.passport.number` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.passport.org.name` also fillable by `base` source [#121]
- Field with path `additional_info.vehicle.notes` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].identifiers.pts` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].owner.org.name` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].owner.org.tin` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].owner.org.kpp` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].owner.org.ogrn` also fillable by `base` source [#121]
- Field with path `registration_actions.items[].attributes` also fillable by `base` source [#121]
- Field with path `registration_actions.has_annulment` also fillable by `base` source [#121]
- Field with path `leasings.items[].tin` also fillable by `base` source [#121]
- Field with path `leasings.items[].company.name` also fillable by `base` source [#121]
- Field with path `leasings.items[].lessor.company.name` also fillable by `base` source [#121]
- Field with path `leasings.items[].date.event` also fillable by `base` source [#121]
- Field with path `leasings.used_in_leasing` also fillable by `base` source [#121]

[#121]:https://github.com/avtocod/specs/issues/121

## v3.23.1

### Changed

- `SpecificationsTest::testFieldsListAndReportSchemaAreSame` improved [#111]

### Fixed

- Field with path `identifiers.vehicle.body` also fallible by `gibdd.history` source in `./fields/default/fields_list.json` [#111]

[#111]:https://github.com/avtocod/specs/issues/111

## v3.23.0

### Added

- Source `pledge.fnp` [#117]

### Changed

- Field with path `pledges.items[].date.event` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].number` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].type` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].in_pledge` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgors[].name` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgors[].type` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgors[].dob` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgees[].name` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgees[].type` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].pledgees[].dob` also fillable by `pledge.fnp` source [#117]
- Field with path `pledges.items[].data` also fillable by `pledge.fnp` source [#117]

[#117]:https://github.com/avtocod/specs/issues/117

## v3.22.0

### Changed

- Updated vehicles marks and models specs [#113]

[#113]:https://github.com/avtocod/specs/issues/113

## v3.21.0

### Added

- Source `regactions.registry` [#115]
- Field with path `tech_data.engine.standarts.emission.euro` [#115]
- Field with path `additional_info.vehicle.segment.euro.code` [#115]
- Field with path `additional_info.vehicle.segment.euro.description` [#115]
- Field with path `registration_actions.items[].actuality.date` [#115]

### Changed

- Field with path `identifiers.vehicle.vin` also fillable by `regactions.registry` source [#115]
- Field with path `identifiers.vehicle.body` also fillable by `regactions.registry` source [#115]
- Field with path `identifiers.vehicle.chassis` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.brand.name.original` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.body.number` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.year` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.engine.fuel.type` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.engine.number` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.engine.volume` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.engine.power.hp` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.weight.netto` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.weight.max` also fillable by `regactions.registry` source [#115]
- Field with path `tech_data.wheel.position` also fillable by `regactions.registry` source [#115]
- Field with path `additional_info.vehicle.category.code` also fillable by `regactions.registry` source [#115]
- Field with path `additional_info.vehicle.category.description` also fillable by `regactions.registry` source [#115]
- Field with path `additional_info.vehicle.owner.type` also fillable by `regactions.registry` source [#115]
- Field with path `additional_info.vehicle.owner.geo` also fillable by `regactions.registry` source [#115]
- Field with path `ownership.history.items[].date.start` also fillable by `regactions.registry` source [#115]
- Field with path `ownership.history.items[].owner.type` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].date.start` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].date.end` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].owner.type` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].owner.org.name` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].owner.org.tin` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].type` also fillable by `regactions.registry` source [#115]
- Field with path `registration_actions.items[].geo` also fillable by `regactions.registry` source [#115]

[#115]:https://github.com/avtocod/specs/issues/115

## v3.20.0

### Added

- Source `base.alt` [#109]

### Changed

- Field with path `insurance.osago.items[].policy.number` also fillable by `base`, `base.ext`, `base.alt` [#101]
- Field with path `insurance.osago.items[].policy.series` also fillable by `base`, `base.ext`, `base.alt` [#101]
- Field with path `insurance.osago.items[].date.start` also fillable by `base`, `base.ext`, `base.alt` [#101]
- Field with path `insurance.osago.items[].date.end` also fillable by `base`, `base.ext`, `base.alt` [#101]
- Field with path `insurance.osago.items[].insurer.name` also fillable by `base`, `base.ext`, `base.alt` [#101]
- Field with path `additional_info.vehicle.category.code` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.owner.type` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.owner.phone_number` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.owner.geo` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.passport.number` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.passport.org.name` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.sts.date.receive` also fillable by `base.alt` [#109]
- Field with path `additional_info.vehicle.passport.date.receive` also fillable by `base.alt` [#109]
- Field with path `calculate.osago.coefficients.regional.value` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.body` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.chassis` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.pts` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.reg_num` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.sts` also fillable by `base.alt` [#109]
- Field with path `identifiers.vehicle.vin` also fillable by `base.alt` [#109]
- Field with path `ownership.history.items[].date.start` also fillable by `base.alt` [#109]
- Field with path `ownership.history.items[].date.end` also fillable by `base.alt` [#109]
- Field with path `ownership.history.items[].owner.type` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].date.end` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].date.start` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].geo` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].identifiers.pts` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].identifiers.sts` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.org.kpp` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.org.name` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.org.ogrn` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.org.tin` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.phone_number` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].owner.type` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].reg_num` also fillable by `base.alt` [#109]
- Field with path `registration_actions.items[].type` also fillable by `base.alt` [#109]
- Field with path `tech_data.body.color.name` also fillable by `base.alt` [#109]
- Field with path `tech_data.body.color.type` also fillable by `base.alt` [#109]
- Field with path `tech_data.body.number` also fillable by `base.alt` [#109]
- Field with path `tech_data.brand.name.original` also fillable by `base.alt` [#109]
- Field with path `tech_data.chassis.number` also fillable by `base.alt` [#109]
- Field with path `tech_data.drive.type` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.fuel.type` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.model.name` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.number` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.power.hp` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.power.kw` also fillable by `base.alt` [#109]
- Field with path `tech_data.engine.volume` also fillable by `base.alt` [#109]
- Field with path `tech_data.type.name` also fillable by `base.alt` [#109]
- Field with path `tech_data.weight.max` also fillable by `base.alt` [#109]
- Field with path `tech_data.weight.netto` also fillable by `base.alt` [#109]
- Field with path `tech_data.year` also fillable by `base.alt` [#109]
- Field with path `tech_data.wheel.position` also fillable by `base.alt` [#109]

[#101]:https://github.com/avtocod/specs/issues/101
[#109]:https://github.com/avtocod/specs/issues/109

## v3.19.0

### Added

- Source `dtp.registry` [#105]

### Changed

- Field `additional_info.vehicle.owner.phone_number` description [#107]
- Field with path `accidents.history.items[].number` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].accident.date` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].type` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].state` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].vehicle.brand.name` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].vehicle.model.name` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].vehicle.year` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].geo` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].damage.points` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].damage.codes` also fillable by `dtp.registry` [#105]
- Field with path `accidents.history.items[].actuality.date` also fillable by `dtp.registry` [#105]

[#105]:https://github.com/avtocod/specs/issues/105
[#107]:https://github.com/avtocod/specs/issues/107

## v3.18.0

### Added

- Field with path `accidents.history.items[].actuality.date` [#103]

[#103]:https://github.com/avtocod/specs/issues/103

## v3.17.0

### Added

- Source `fines.alt` [#97]

### Changed

- Field with path `fines.items[].date.event` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].article.code` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].article.description` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].description` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].vendor.name` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].amount.value` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].amount.total` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].discount.percent` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].discount.date.end` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].is_paid` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.user.name` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.user.tin` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.user.kpp` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.bank.account.number` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.bank.name` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.bank.bik` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.payment.purpose` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.kbk` also fillable by `fines.alt` [#97]
- Field with path `fines.items[].wire.okato` also fillable by `fines.alt` [#97]
- Field with path `fines.has_fines` also fillable by `fines.alt` [#97]

[#97]:https://github.com/avtocod/specs/issues/97

## v3.16.0

### Added

- Source `ads.price` [#89]
- Field with path `market_prices.ads.items[].amount.max` [#89]
- Field with path `market_prices.ads.items[].amount.min` [#89]
- Field with path `market_prices.ads.items[].amount.optimal` [#89]
- Field with path `market_prices.ads.items[].currency.type` [#89]
- GitHub actions for a tests running
- `@covers` annotations for tests

[#89]:https://github.com/avtocod/specs/issues/89

### Changed

- Maximal `illuminate/support` packages version now is `6.*`
- Field with path `mileages.items[].filled_by.source` now may have value `customs.base` [#94]

[#94]:https://github.com/avtocod/specs/issues/94

## v3.15.1

### Fixed

- Fixed typo of possible value for `service_history.items[].service.type`

## v3.15.0

### Added

- Field with path `mileages.items[].filled_by.source` [#91]

[#91]:https://github.com/avtocod/specs/issues/91

## v3.14.0

### Added

- Field with path `registration_actions.items[].owner.phone_number` [#83]

[#83]:https://github.com/avtocod/specs/issues/83

## v3.13.0

### Added

- Source `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].policy.is_active` [#86]

### Changed

- Field with path `insurance.osago.items[].policy.number` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].policy.series` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].restrictions.type` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].date.end` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].date.start` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].insurer.name` also fillable by `ramiosago.base.ext` [#86]
- Field with path `insurance.osago.items[].number` also fillable by `ramiosago.base.ext` [#86]

### Fixed

- Field with path `insurance.osago.items[].date.end` also fillable by `ramiosago.base` in `fields_list.json` [#86]
- Field with path `insurance.osago.items[].date.start` also fillable by `ramiosago.base` in `fields_list.json` [#86]
- Makefile task `test-php` now run only `composer test` command. It's fix double `phpstan` check call

[#86]:https://github.com/avtocod/specs/issues/86

## v3.12.0

### Added

- Source `service.history` [#79]
- Field with path `service_history.items[].dealer.name` [#79]
- Field with path `service_history.items[].dealer.branch.name` [#79]
- Field with path `service_history.items[].date.start` [#79]
- Field with path `service_history.items[].date.end` [#79]
- Field with path `service_history.items[].amount.value` [#79]
- Field with path `service_history.items[].amount.currency` [#79]
- Field with path `service_history.items[].type` [#79]
- Field with path `service_history.items[].service.type` [#79]
- Field with path `service_history.items[].service.content` [#79]
- Field with path `service_history.items[].service.spare_parts` [#79]
- Field with path `service_history.items[].service.recommendations` [#79]
- Field with path `service_history.items[].service.is_planned` [#79]
- Field with path `service_history.items[].sale.is_credit` [#79]
- Field with path `service_history.items[].sale.is_new` [#79]
- Field with path `service_history.items[].equipment.content` [#79]
- Field with path `service_history.items[].insurance.type` [#79]
- Field with path `service_history.items[].insurance.date.start` [#79]
- Field with path `service_history.items[].insurance.date.end` [#79]
- Field with path `service_history.items[].client.type` [#79]
- Field with path `service_history.items[].geo` [#79]
- Field with path `service_history.items[].vehicle.brand.name` [#79]
- Field with path `service_history.items[].vehicle.model.name` [#79]
- Field with path `service_history.items[].vehicle.year` [#79]
- Field with path `service_history.items[].vehicle.mileage` [#79]
- Field with path `service_history.items[].vehicle.body.doors` [#79]
- Field with path `service_history.items[].vehicle.body.type` [#79]
- Field with path `service_history.items[].vehicle.body.color` [#79]
- Field with path `service_history.items[].vehicle.engine.number` [#79]
- Field with path `service_history.items[].vehicle.engine.type` [#79]
- Field with path `service_history.items[].vehicle.engine.volume` [#79]
- Field with path `service_history.items[].vehicle.engine.power.hp` [#79]
- Field with path `service_history.items[].vehicle.transmission.type` [#79]
- Field with path `service_history.items[].vehicle.wheel.position` [#79]
- Field with path `service_history.items[].vehicle.drive.type` [#79]
- Field with path `service_history.items[].vehicle.notes` [#79]
- Field with path `service_history.items[].vehicle.equipment.type` [#79]
- Field with path `service_history.items[].vehicle.identifiers.body` [#79]
- Field with path `service_history.items[].vehicle.identifiers.vin` [#79]
- Field with path `service_history.items[].vehicle.identifiers.chassis` [#79]

[#79]:https://github.com/avtocod/specs/issues/79

## v3.11.0

### Added

- Field with path `fines.items[].date.accident` [#81]

[#81]:https://github.com/avtocod/specs/issues/81

## v3.10.1

### Changed

- Description for field `additional_info.vehicle.owner.phone_number` [#77]

## v3.10.0

### Added

- Source `references.transdekra` [#71]
- Field with path `additional_info.catalog.transdekra.items[].rsa_code` [#71]
- Field with path `additional_info.catalog.transdekra.items[].modification_id` [#71]
- Field with path `additional_info.catalog.transdekra.items[].relevance` [#71]
- Source `gibdd.fines` [#73]
- Field with path `fines.items[].photos[].type` [#73]
- Field with path `fines.items[].photos[].uri` [#73]
- Field with path `additional_info.vehicle.owner.phone_number` [#75]
- Field with path `additional_info.vehicle.owner.geo.postal_code` [#75]

### Changed

- Field with path `fines.items[].date.event` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].article.code` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].article.description` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].description` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].vendor.name` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].amount.value` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].amount.total` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].discount.percent` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].discount.date.end` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].is_paid` also fillable by `gibdd.fines` [#73]
- Field with path `fines.items[].wire.kbk` also fillable by `gibdd.fines` [#73]
- Field with path `fines.has_fines` also fillable by `gibdd.fines` [#73]

## v3.9.0

### Added

- Field with path `pledges_nbki.items[].date.end` [#69]
- Field with path `pledges_nbki.items[].note` [#69]
- Field with path `pledges_nbki.items[].vehicle.color.name` [#69]
- Field with path `pledges_nbki.items[].vehicle.model.name` [#69]
- Field with path `pledges_nbki.items[].vehicle.year` [#69]
- Field with path `pledges_nbki.items[].vehicle.identifiers.vin` [#69]
- Field with path `pledges_nbki.items[].vehicle.identifiers.pts` [#69]
- Field with path `pledges_nbki.items[].vehicle.identifiers.body` [#69]
- Field with path `pledges_nbki.items[].vehicle.identifiers.chassis` [#69]
- Field with path `pledges_nbki.items[].vehicle.identifiers.engine`[#69]
- Field with path `pledges_nbki.items[].in_pledge` [#69]

## v3.8.0

### Added

- Field with path `accidents.history.items[].damage.codes` [#67]

## v3.7.0

### Changed

- **PHP SDK** minimal `PHP` version now is `7.1.3`
- **PHP SDK** maximal `illuminate/support` dependency version now is `5.8.x`

## v3.6.0

### Added

- Field with path `registration_actions.has_annulment` [#63]
- Field with path `registration_actions.items[].usage_allowed` [#63]
- Field with path `registration_actions.items[].attributes` [#61]

## v3.5.0

### Added

- Field with path `ownership.history.items[].last_operation.code` [#56]
- Field with path `ownership.history.items[].last_operation.description` [#56]
- Added casting to `array`|`object` for result of method `Specifications::getJsonFileContent()`

### Changed

- [json-schema][json-schema] `./reports/default/json-schema.json` updated [#56]
- `./reports/default/examples/empty.json` updated [#56]
- `./reports/default/examples/full.json` updated [#56]
- `./fields/default/fields_list.json` updated [#56]

## v3.4.0

### Added

- Added vehicle model types specifications `types.json`
- **PHP SDK** method `getVehicleModelsTypesSpecification`
- **PHP SDK** protected method `getVehicleTypeAliasById`
- **PHP SDK** protected method `getVehicleModelsSpecificationFilePath`
- Extended support for models of cars, new model files are grouped by vehicle type (example: `models_bus.json` - cars)

## v3.3.1

### Fixed

- Vin code in examples changed from `C5KY36SZRBD974789` to `EXAMPL0V1N1000000`

## v3.3.0

### Added

- Field with path `registration_actions.items[].owner.org.tin` [#51]
- Field with path `registration_actions.items[].owner.org.kpp` [#51]
- Field with path `registration_actions.items[].owner.org.ogrn` [#51]

### Changed

- [json-schema][json-schema] `./reports/default/json-schema.json` updated [#51]
- `./reports/default/examples/empty.json` updated [#51]
- `./reports/default/examples/full.json` updated [#51]
- `./fields/default/fields_list.json` updated [#51]

## v3.2.0

### Added

- Field with path `ads.history.items[].title`
- Field with path `ads.history.items[].text`
- Field with path `ads.history.items[].date.publish`
- Field with path `ads.history.items[].seller.name`
- Field with path `ads.history.items[].seller.phones`
- Field with path `ads.history.items[].geo`
- Field with path `ads.history.items[].price.value`
- Field with path `ads.history.items[].photos.local`
- Field with path `ads.history.items[].photos.board`
- Field with path `ads.history.items[].photos.grz`
- Field with path `ads.history.items[].is_sold`
- Field with path `ads.history.items[].is_closed`
- Field with path `ads.history.items[].vehicle.brand.name`
- Field with path `ads.history.items[].vehicle.model.name`
- Field with path `ads.history.items[].vehicle.identifiers.vin`
- Field with path `ads.history.items[].vehicle.identifiers.chassis`
- Field with path `ads.history.items[].vehicle.year`
- Field with path `ads.history.items[].vehicle.condition`
- Field with path `ads.history.items[].vehicle.wheel.position`
- Field with path `ads.history.items[].vehicle.transmission.type`
- Field with path `ads.history.items[].vehicle.drive.type`
- Field with path `ads.history.items[].vehicle.passport.type`
- Field with path `ads.history.items[].vehicle.doors.count`
- Field with path `ads.history.items[].vehicle.owners.count`
- Field with path `ads.history.items[].vehicle.engine.power.hp`
- Field with path `ads.history.items[].vehicle.engine.volume`
- Field with path `ads.history.items[].vehicle.engine.fuel.type`
- Field with path `ads.history.items[].vehicle.body.type`
- Field with path `ads.history.items[].vehicle.body.color.name`
- Field with path `ads.history.items[].vehicle.mileage`
- Field with path `ads.history.items[].vehicle.is_cleared`

### Changed

- [json-schema][json-schema] `./reports/default/json-schema.json` updated
- `./reports/default/examples/empty.json` updated
- `./reports/default/examples/full.json` updated

## v3.1.0

### Added

- **PHP SDK** method `version` _(returns current package version)_

## v3.0.0

### Removed

- File `./fields/default/examples/blank.json`

### Added

- Repository `Makefile`
- File `./sources/default/json-schema.json` ([json-schema][json-schema] for `./sources/default/sources_list.json`)
- File `./fields/default/json-schema.json` ([json-schema][json-schema] for `./fields/default/fields_list.json`)
- File `./identifiers/default/json-schema.json` ([json-schema][json-schema] for `./identifiers/default/types_list.json`)
- File `./reports/default/json-schema.json` ([json-schema][json-schema] for `./reports/default/examples/*.json`)
- **PHP SDK** method `getFieldsJsonSchema`
- **PHP SDK** method `getSourcesJsonSchema`
- **PHP SDK** method `getIdentifierTypesJsonSchema`
- **PHP SDK** method `getReportJsonSchema`

### Changed

- Branch `v2` marked as outdated (and will no longer supported). Actual branch - `v3`
- Unit tests now uses [json-schema][json-schema] validation
- File `./fields/default/fields_list.json` contains small typo fixes
- File `./fields/default/examples/empty.json` moved into directory `./reports/default/examples`
- File `./fields/default/examples/full.json` moved into directory `./reports/default/examples`
- Each source in `./sources/default/sources_list.json` now contains boolean property `enabled`. Sources `tech.base` and `base.taxi` marked as disabled
- **PHP SDK** method `getReportExample` now accepts 3rd argument `bool $as_array = true` and can returns `array` or `object`
- **PHP SDK** protected method `getJsonFileAsArray` renamed to `getJsonFileContent` and accepts 2nd argument `bool $as_array = true` and can returns `array` or `object`

## v2.13.0

### Added

- `fillable_by` field for fields specification [#34]
- Source `tech.base`
- Source `references.base`
- Source `av.taxi`
- Source `pledge.house`

[#34]:https://github.com/avtocod/specs/issues/34

## v2.12.0

### Added

- Field with path `repairs.history.items[].assessor.name` [#37]

### Fixed

- Field with path `repairs.history.items[].insurer.name` has a duplicate, one instance has been deleted [#37]

[#37]:https://github.com/avtocod/specs/issues/37

## v2.11.0

### Changed

- Migrate to the [Travis CI][travis-ci]
- **PHP SDK** minimal PHP version now is 7.0 _([version 5.6 is not supported since 31 Dec 2018][php-supported-versions])_
- **PHP SDK** code a little bit refactored for PHP version 7.0

### Added

- **PHP SDK** Static code analyzer `phpstan` installed as `dev` dependency

[php-supported-versions]:http://php.net/supported-versions.php
[travis-ci]:https://travis-ci.org/avtocod/specs

## v2.10.0

### Added

- Vehicle marks specifications
- Vehicle models specifications
- **PHP SDK** object `VehicleMark`
- **PHP SDK** object `VehicleModel`
- **PHP SDK** method `getVehicleMarksSpecification`
- **PHP SDK** method `getVehicleModelsSpecification`

## v2.9.0

### Added

- Field with path `additional_info.vehicle.modifications.was_modificated` [#25]
- Field with path `registration_actions.items[].identifiers.pts` [#27]
- Field with path `registration_actions.items[].identifiers.sts` [#27]
- Field with path `additional_info.vehicle.passport.has_dublicate` [#27]

[#25]:https://github.com/avtocod/specs/issues/25
[#27]:https://github.com/avtocod/specs/issues/27

## v2.8.0

### Added

- Field with path `accidents.has_accidents`
- Field with path `fines.has_fines`

## v2.7.0

### Added

- Field with path `tech_data.brand.logotype.uri`
- Field with path `insurance.osago.items[].date.end`
- Field with path `calculate.osago.price.current.yearly.min`
- Field with path `calculate.osago.price.current.yearly.max`
- Field with path `calculate.osago.price.moscow.yearly.min`
- Field with path `calculate.osago.price.moscow.yearly.max`
- Field with path `calculate.osago.price.moscow_region.yearly.min`
- Field with path `calculate.osago.price.moscow_region.yearly.max`

## v2.6.0

### Added

- Field with path `taxi.history.items[].license.issued`
- Field with path `taxi.history.items[].license.status`
- Field with path `taxi.history.items[].company.address`
- Field with path `taxi.history.items[].number_plate.is_yellow`
- Field with path `taxi.history.items[].vehicle.brand.normalized`
- Field with path `taxi.history.items[].vehicle.model.normalized`
- Field with path `taxi.history.items[].vehicle.color`
- Field with path `taxi.history.items[].vehicle.sts.number`
- Field with path `taxi.history.items[].vehicle.sts.date.receive`
- Field with path `taxi.history.items[].region.code`
- Field with path `taxi.history.items[].cancel.reason`
- Field with path `taxi.history.items[].cancel.note`

## v2.5.0

### Added

- Field with path `leasings.items[].lessor.company.name`
- Field with path `leasings.used_in_leasing`

## v2.4.0

### Added

- Field with path `fines.items[].article.code`
- Field with path `fines.items[].article.description`

## v2.3.0

### Added

- Field with path `accidents.history.items[].org.name` [#12]

## v2.2.0

### Added

- Field with path `accidents.insurance.items[].date.event`
- Field with path `accidents.insurance.items[].insurer.type`
- Field with path `accidents.insurance.items[].accident.description`
- Field with path `accidents.insurance.items[].damage.raw`
- Field with path `accidents.history.items[].damage.raw`

## v2.1.0

### Added

- Field with path `pledges.items[].type` [#9]
- Field with path `pledges.items[].in_pledge` [#9]
- Repository issues templates
- Repository PR template

## v2.0.0

### Added

- Field with path `diagnostic_cards.items[].inspection.place`
- Field with path `restrictions.registration_actions.has_restrictions`
- Field with path `taxi.used_in_taxi`
- Field with path `utilizations.was_utilized`
- Field with path `stealings.is_wanted`
- Field with path `customs.history.items[].specification.raw`
- Report example `./fields/default/examples/full.json`
- Report example `./fields/default/examples/empty.json`
- Source `base.moscow`
- Source `customs.base`

### Changed

- Fields paths now follows next rule - if **path** element contains some iterable data inside, path element ends with `[]`
- Fields types `number` changed to `numeric`
- Field with path `tech_data.engine.volume` types now is `['float']`
- Field with path `tech_data.engine.power.hp` types now is `['float']`
- Field with path `tech_data.engine.power.kw` types now is `['float']`
- Field with path `calculate.tax.moscow.yearly.amount` types now is `['integer']`
- Field with path `calculate.tax.regions.yearly.amount` types now is `['integer']`
- Field with path `calculate.osago.coefficients.regional.value` types now is `['float']`
- Field with path `calculate.osago.price.current.yearly.amount` types now is `['integer']`
- Field with path `calculate.osago.price.moscow.yearly.amount` types now is `['integer']`
- Field with path `calculate.osago.price.moscow_region.yearly.amount` types now is `['integer']`
- Field with path `accidents.history.items[].vehicle.year` types now is `['integer']`
- Field with path `fines.items[].amount.value` types now is `['float']`
- Field with path `fines.items[].amount.total` types now is `['float']`
- Field with path `fines.items[].discount.percent` types now is `['float']`
- Field with path `car_price.items[].engine.volume` types now is `['float']`
- File `identifiers_types_list.json` renamed to `types_list.json`
- Internal structure in file `types_list.json`
- Internal structure in file `sources_list.json`
- Readme file totally re-writed
- PHP SDK require PHP version `5.6.4` and above
- PHP SDK now require `illuminate/support` package
- PHP SDK "specifications" methods in class `Specifications` now returns Collections of typed objects (array before)
- Minimal `phpunit/phpunit` version now is `5.7.10`
- Tests updated
- CI configuration updated

### Removed

- File `./CODE_OF_CONDUCT.md`
- File `./CONTRIBUTING.md`
- File `./.styleci.yml` (configuration transferred into `styleci.io`)
- Fields **names**
- Report example `./fields/default/examples/blank.json`
- Report example `./fields/default/examples/WBAFG41000L194195.json`
- Report example `./fields/default/examples/Z94CB41AAGR323020.json`
- Report example `./fields/default/examples/A1111111111111111.json`

[keepachangelog]:https://keepachangelog.com/en/1.0.0/
[semver]:https://semver.org/spec/v2.0.0.html
[json-schema]:https://json-schema.org
[#51]:https://github.com/avtocod/specs/issues/51
[#12]:https://github.com/avtocod/specs/issues/12
[#9]:https://github.com/avtocod/specs/issues/9
