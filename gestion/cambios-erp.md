# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-09 17:57 · inventy-erp `c104f45f..7d2e7812`

Último commit: feat(inventory): mostrar el concepto de ajuste en los movimientos (#1638)

**61** archivos de interfaz cambiaron · **2** textos quitados · **0** guías afectadas.

### Cambios en el menú

- ➕ Alertas de mantenimiento
- ➕ Calificaciones
- ➕ Citas
- ➕ Orden rápida
- ➕ Puestos de trabajo
- ➕ Tiempos de técnicos

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/workshop/alerts/index.tsx`
- `resources/js/pages/workshop/appointments/components/appointment-form-modal.tsx`
- `resources/js/pages/workshop/appointments/components/cancel-appointment-modal.tsx`
- `resources/js/pages/workshop/appointments/components/reschedule-appointment-modal.tsx`
- `resources/js/pages/workshop/appointments/index.tsx`
- `resources/js/pages/workshop/appointments/settings.tsx`
- `resources/js/pages/workshop/bays/components/generate-workshop-bays-modal.tsx`
- `resources/js/pages/workshop/bays/components/workshop-bay-form-modal.tsx`
- `resources/js/pages/workshop/bays/index.tsx`
- `resources/js/pages/workshop/orders/components/service-order-alert-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-bay-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-parking-card.tsx`
- `resources/js/pages/workshop/orders/components/service-order-pause-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-photo-qr-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-portal-card.tsx`
- `resources/js/pages/workshop/orders/components/service-order-rating-card.tsx`
- `resources/js/pages/workshop/orders/components/service-order-signature-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-signatures-section.tsx`
- `resources/js/pages/workshop/orders/components/service-order-timer-card.tsx`
- `resources/js/pages/workshop/orders/quick-create.tsx`
- `resources/js/pages/workshop/public/booking-invalid.tsx`
- `resources/js/pages/workshop/public/booking.tsx`
- `resources/js/pages/workshop/public/photo-upload-invalid.tsx`
- `resources/js/pages/workshop/public/photo-upload.tsx`
- `resources/js/pages/workshop/public/portal-invalid.tsx`
- `resources/js/pages/workshop/public/portal.tsx`
- `resources/js/pages/workshop/public/rating-invalid.tsx`
- `resources/js/pages/workshop/public/rating.tsx`
- `resources/js/pages/workshop/public/yard-invalid.tsx`
- `resources/js/pages/workshop/public/yard.tsx`
- `resources/js/pages/workshop/reports/ratings/index.tsx`
- `resources/js/pages/workshop/reports/technicians/index.tsx`
- `resources/js/pages/workshop/vehicles/components/dismiss-maintenance-alert-modal.tsx`
- `resources/js/pages/workshop/vehicles/components/maintenance-alert-list.tsx`
- `resources/js/pages/workshop/vehicles/components/maintenance-alert-modal.tsx`
- `resources/js/pages/workshop/vehicles/show.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/components/workshop/appointments.ts` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/workshop/signature-pad.ts` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/inventory/movements/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/workshop/alerts/index.tsx` (nuevo): 0 texto(s) quitados, 12 agregados
- `resources/js/pages/workshop/appointments/components/appointment-form-modal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/appointments/components/cancel-appointment-modal.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/appointments/components/reschedule-appointment-modal.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/appointments/index.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/workshop/appointments/settings.tsx` (nuevo): 0 texto(s) quitados, 33 agregados
- `resources/js/pages/workshop/bays/components/generate-workshop-bays-modal.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/workshop/bays/components/workshop-bay-form-modal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/bays/index.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/workshop/dashboard/components/workshop-capacity-modal.tsx` (modificado): 1 texto(s) quitados, 22 agregados
- `resources/js/pages/workshop/dashboard/index.tsx` (modificado): 1 texto(s) quitados, 3 agregados
- `resources/js/pages/workshop/orders/components/order-form.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/orders/components/service-order-bay-modal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/orders/components/service-order-invoice-modal.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/orders/components/service-order-parking-card.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/workshop/orders/components/service-order-pause-modal.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/orders/components/service-order-photo-qr-modal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/orders/components/service-order-photos-section.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/workshop/orders/components/service-order-portal-card.tsx` (nuevo): 0 texto(s) quitados, 12 agregados
- `resources/js/pages/workshop/orders/components/service-order-rating-card.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/workshop/orders/components/service-order-signature-modal.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/workshop/orders/components/service-order-signatures-section.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/workshop/orders/components/service-order-timer-card.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/workshop/orders/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/orders/quick-create.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/orders/show.tsx` (modificado): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/workshop/public/booking-invalid.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/public/booking.tsx` (nuevo): 0 texto(s) quitados, 21 agregados
- `resources/js/pages/workshop/public/photo-upload-invalid.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/workshop/public/photo-upload.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/workshop/public/portal-invalid.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/workshop/public/portal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/public/rating-invalid.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/workshop/public/rating.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/workshop/public/yard-invalid.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/public/yard.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/workshop/reports/ratings/index.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/workshop/reports/technicians/index.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/workshop/vehicles/components/dismiss-maintenance-alert-modal.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/workshop/vehicles/components/maintenance-alert-modal.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/workshop/vehicles/show.tsx` (nuevo): 0 texto(s) quitados, 12 agregados

</details>

### Qué actualizó Claude

- Guías existentes: ninguna afectada por este cambio (0 textos quitados con guía).
- Nueva sección **Taller** (`docs/taller/index.md`), agregada al `nav` (Más módulos › Taller) y a la portada.
- Glosario: nuevos términos **Orden rápida** y **Puesto de trabajo**.
- 25 capturas provisionales creadas; pendientes de `npm run capturas` con el módulo Taller activo en la demo.

Guías nuevas (`estado: borrador`, textos verificados en el código de `7d2e7812`, falta prueba funcional):

- `taller/orden-rapida.md` — Taller › Orden rápida (5 pasos).
- `taller/citas.md` — Taller › Citas: configuración, agendar y convertir en orden (5 pasos).
- `taller/alertas-mantenimiento.md` — Taller › Alertas de mantenimiento (5 pasos).
- `taller/puestos-de-trabajo.md` — Taller › Puestos de trabajo (4 pasos).
- `taller/calificaciones.md` — Taller › Calificaciones (3 pasos).
- `taller/tiempos-tecnicos.md` — Taller › Tiempos de técnicos (3 pasos).

## 2026-10-01 19:06 · inventy-erp `d6fb7d41..a90cbe5b`

Último commit: fix(pos): permitir vender sin stock cuando "Vender con stock en negativo" está activo (#1542)

**16** archivos de interfaz cambiaron · **1** textos quitados · **0** guías afectadas.

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/pos/price-list-selector.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/components/pos/variant-selection.ts` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/cashregister/registers/cash-register-form-modal.tsx` (modificado): 0 texto(s) quitados, 1 agregados

</details>

## 2026-10-01 12:13 · inventy-erp `8c995488..d6fb7d41`

Último commit: feat(sales): notas crédito a favor del cliente en devoluciones y notas manuales 91-22 (#1534)

**156** archivos de interfaz cambiaron · **32** textos quitados · **0** guías afectadas.

### Cambios en el menú

- ➕ Descuentos de empresa
- ➕ Descuentos de proveedor
- ➕ Importar precios
- ➕ Notas crédito

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/admin/tenants/clone.tsx`
- `resources/js/pages/expenses/advance-imports/create.tsx`
- `resources/js/pages/expenses/advance-imports/show.tsx`
- `resources/js/pages/expenses/components/CounterLinesEditor.tsx`
- `resources/js/pages/income/advance-imports/create.tsx`
- `resources/js/pages/income/advance-imports/show.tsx`
- `resources/js/pages/income/components/CustomerCreditNotePickerTable.tsx`
- `resources/js/pages/products/parts/CustomerReferencesSection.tsx`
- `resources/js/pages/products/price-imports/components/PriceImportPreviewTable.tsx`
- `resources/js/pages/products/price-imports/create.tsx`
- `resources/js/pages/products/price-imports/show.tsx`
- `resources/js/pages/sales/customer-credit-notes/CreditNoteLinesTable.tsx`
- `resources/js/pages/sales/customer-credit-notes/CustomerCreditNoteForm.tsx`
- `resources/js/pages/sales/customer-credit-notes/create.tsx`
- `resources/js/pages/sales/customer-credit-notes/edit.tsx`
- `resources/js/pages/sales/customer-credit-notes/index.tsx`
- `resources/js/pages/sales/customer-credit-notes/show.tsx`
- `resources/js/pages/sales/report/company-discounts/index.tsx`
- `resources/js/pages/sales/report/supplier-discounts/index.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/contacts/form/no-taxes-checkbox.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/contacts/location-modal.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/components/pos/payment-modal.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/pos/payment-numpad.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/pos/purchase-order-modal.tsx` (eliminado): 2 texto(s) quitados, 0 agregados
- `resources/js/components/pos/purchase-order.ts` (eliminado): 3 texto(s) quitados, 0 agregados
- `resources/js/components/products/PresentationSelect.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/sales/SaleItemsTable.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/sales/credit-note-allocation-modal.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/components/sales/purchase-order-action.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/sales/purchase-order-modal.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/components/sales/purchase-order.ts` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/sales/returns/SaleReturnRefundSection.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/components/treasury/AccountCompensationEntryPreviewModal.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/accounting/settings.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/admin/tenants/clone.tsx` (nuevo): 0 texto(s) quitados, 19 agregados
- `resources/js/pages/admin/tenants/index.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/contacts/show.tsx` (modificado): 4 texto(s) quitados, 2 agregados
- `resources/js/pages/distribution/presales/presale-form.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/distribution/sales-routes/route-customer-edit-modal.tsx` (modificado): 1 texto(s) quitados, 3 agregados
- `resources/js/pages/distribution/sales-routes/sales-route-form-modal.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/distribution/sales-routes/show.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/expenses/advance-imports/create.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/expenses/advance-imports/import-state.ts` (nuevo): 0 texto(s) quitados, 14 agregados
- `resources/js/pages/expenses/advance-imports/show.tsx` (nuevo): 0 texto(s) quitados, 25 agregados
- `resources/js/pages/expenses/components/CounterLinesEditor.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/expenses/components/VoidExpenseDialog.tsx` (modificado): 1 texto(s) quitados, 0 agregados
- `resources/js/pages/expenses/form.tsx` (modificado): 2 texto(s) quitados, 4 agregados
- `resources/js/pages/expenses/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/expenses/movement-type.ts` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/expenses/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/expenses/source-account-reference.ts` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/hr/employees/create.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/income/advance-copy.ts` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/income/advance-imports/create.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/income/advance-imports/import-state.ts` (nuevo): 0 texto(s) quitados, 14 agregados
- `resources/js/pages/income/advance-imports/show.tsx` (nuevo): 0 texto(s) quitados, 26 agregados
- `resources/js/pages/income/components/CustomerCreditNotePickerTable.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/income/form.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/income/index.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/income/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/products/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/products/parts/CustomerReferencesSection.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/products/parts/PresentationsTab.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/products/parts/presentation-name.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/products/price-imports/components/PriceImportPreviewTable.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/products/price-imports/components/price-import-helpers.ts` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/products/price-imports/create.tsx` (nuevo): 0 texto(s) quitados, 15 agregados
- `resources/js/pages/products/price-imports/show.tsx` (nuevo): 0 texto(s) quitados, 23 agregados
- `resources/js/pages/products/show.tsx` (modificado): 11 texto(s) quitados, 0 agregados
- `resources/js/pages/purchases/suppliers/create.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/purchases/suppliers/edit.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/purchases/suppliers/imports/components/ImportPreviewTable.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/suppliers/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-credit-notes/CreditNoteLinesTable.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/sales/customer-credit-notes/CustomerCreditNoteForm.tsx` (nuevo): 0 texto(s) quitados, 22 agregados
- `resources/js/pages/sales/customer-credit-notes/create.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-credit-notes/electronic-emission.ts` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/customer-credit-notes/index.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/sales/customer-credit-notes/show.tsx` (nuevo): 0 texto(s) quitados, 22 agregados
- `resources/js/pages/sales/customers/imports/components/ImportPreviewTable.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/customers/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/recurring-sale-invoices/RecurringInvoiceItemsTable.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/report/company-discounts/index.tsx` (nuevo): 0 texto(s) quitados, 17 agregados
- `resources/js/pages/sales/report/supplier-discounts/index.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/sales/returns/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/sale-invoices/create.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/sale-invoices/edit.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/sale-invoices/show.tsx` (modificado): 1 texto(s) quitados, 3 agregados
- `resources/js/pages/settings/components/inventory-section.tsx` (modificado): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/treasury/account-compensations/create.tsx` (modificado): 5 texto(s) quitados, 11 agregados
- `resources/js/pages/treasury/account-compensations/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/treasury/account-compensations/void-copy.ts` (nuevo): 0 texto(s) quitados, 2 agregados

</details>

