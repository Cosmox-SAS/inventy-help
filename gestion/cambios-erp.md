# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-21 17:47 · inventy-erp `f33788484..e8288fd55`

Último commit: feat(users): sugerir contraseña al crear y editar usuarios (#1738)

**63** archivos de interfaz cambiaron · **14** textos quitados · **1** guías afectadas.

### Guías que requieren actualización

- [ ] [recursos-humanos/nomina-electronica.md](../docs/recursos-humanos/nomina-electronica.md)
    - «Enviar todos los pendientes» ya no existe en Inventy

### Cambios en el menú

- ➕ Autorizaciones
- ➕ Mi cuenta
- ➕ Notificaciones
- ➕ Requisiciones
- ➕ Solicitudes de autorización
- ➕ Sugerido de compras

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/authorizations/index.tsx`
- `resources/js/pages/authorizations/settings.tsx`
- `resources/js/pages/authorizations/show.tsx`
- `resources/js/pages/notifications/components/notification-bulk-bar.tsx`
- `resources/js/pages/notifications/index.tsx`
- `resources/js/pages/purchases/report/purchase-suggestion/index.tsx`
- `resources/js/pages/purchases/requisitions/create.tsx`
- `resources/js/pages/purchases/requisitions/edit.tsx`
- `resources/js/pages/purchases/requisitions/form.tsx`
- `resources/js/pages/purchases/requisitions/index.tsx`
- `resources/js/pages/purchases/requisitions/show.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/authorizations/PendingAuthorizationNotice.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/components/notifications/notification-bell.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/components/users/suggested-password-fields.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/authorizations/index.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/authorizations/settings.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/authorizations/show.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/banks/consignations/components/VoidCashDepositDialog.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/banks/consignations/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/distribution/presales/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/expenses/components/VoidExpenseDialog.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/electronic-payroll/index.tsx` (modificado): 3 texto(s) quitados, 3 agregados
- `resources/js/pages/hr/payroll/periods/show.tsx` (modificado): 1 texto(s) quitados, 0 agregados
- `resources/js/pages/income/components/VoidIncomeDialog.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/adjustments/form.tsx` (modificado): 2 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/adjustments/show.tsx` (modificado): 3 texto(s) quitados, 3 agregados
- `resources/js/pages/inventory/cost-adjustments/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/notifications/components/notification-bulk-bar.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/notifications/index.tsx` (nuevo): 0 texto(s) quitados, 12 agregados
- `resources/js/pages/purchases/delivery-notes/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/expense-legalizations/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/purchase-invoices/show.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/report/purchase-suggestion/index.tsx` (nuevo): 0 texto(s) quitados, 20 agregados
- `resources/js/pages/purchases/requisitions/create.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/purchases/requisitions/edit.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/requisitions/form.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/purchases/requisitions/index.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/purchases/requisitions/show.tsx` (nuevo): 0 texto(s) quitados, 24 agregados
- `resources/js/pages/sales/delivery-notes/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/quotes/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/quotes/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/sale-invoices/show.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/settings/components/purchases-section.tsx` (modificado): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/treasury/account-compensations/components/VoidAccountCompensationDialog.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/treasury/account-compensations/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/treasury/money-transfers/components/VoidMoneyTransferDialog.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/treasury/money-transfers/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados

</details>

### Qué actualizó Claude

- [recursos-humanos/nomina-electronica.md](../docs/recursos-humanos/nomina-electronica.md): «Enviar todos los pendientes» ahora es **Transmitir pendientes**; la nómina electrónica se transmite desde que el período está **Liquidada** (ya no hay que esperar a **Pagada**); el período pasa a **Transmitida DIAN** cuando está pagado y la DIAN aceptó todo; nueva fila en *Si algo falla*; resaltado del paso 2 en el recorrido de captura. **Verificada en el código** → `pendiente-validacion`.

Guías nuevas (`borrador`, con capturas provisionales):

- [compras/requisiciones.md](../docs/compras/requisiciones.md) — Compras › Operación › Requisiciones (pedir y gestionar).
- [compras/sugerido-compras.md](../docs/compras/sugerido-compras.md) — Compras › Reportes › Sugerido de compras (1 `PENDIENTE DE VALIDACIÓN FUNCIONAL` sobre **Exportar Excel**).
- [administracion/autorizaciones.md](../docs/administracion/autorizaciones.md) — Configuración › Accesos › Autorizaciones.
- [administracion/solicitudes-autorizacion.md](../docs/administracion/solicitudes-autorizacion.md) — Configuración › Mi cuenta › Solicitudes de autorización.
- [administracion/notificaciones.md](../docs/administracion/notificaciones.md) — Configuración › Mi cuenta › Notificaciones.

«Mi cuenta» es un grupo del menú, no una función: no lleva guía propia. Glosario: se agregaron **Autorización** y **Requisición**.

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

