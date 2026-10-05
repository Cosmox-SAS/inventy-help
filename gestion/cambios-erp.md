# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-05 10:32 · inventy-erp `a90cbe5b..31ac241d`

Último commit: feat(banks): exportar movimientos bancarios a Excel (#1567)

**186** archivos de interfaz cambiaron · **34** textos quitados · **0** guías afectadas.

### Cambios en el menú

- ➕ Disciplinario
- ➕ Envases retornables
- ➕ Faltas del reglamento
- ➕ Llamados de atención
- ➕ Movimientos de envases
- ➕ Ofertas de proveedor
- ➕ Procesos disciplinarios
- ➕ Provisiones por empleado
- ➕ Remisiones de compra
- ➕ Saldos de envases
- ➕ Tipos de envase

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/banks/accounts/overdraft-status.tsx`
- `resources/js/pages/hr/disciplinary/faults/index.tsx`
- `resources/js/pages/hr/disciplinary/processes/components/stage-modals.tsx`
- `resources/js/pages/hr/disciplinary/processes/create.tsx`
- `resources/js/pages/hr/disciplinary/processes/index.tsx`
- `resources/js/pages/hr/disciplinary/processes/show.tsx`
- `resources/js/pages/hr/disciplinary/warnings/index.tsx`
- `resources/js/pages/hr/payroll/reports/provisions-by-employee.tsx`
- `resources/js/pages/inventory/adjustment-concepts/concept-form-modal.tsx`
- `resources/js/pages/inventory/adjustment-concepts/index.tsx`
- `resources/js/pages/inventory/returnable-containers/balances/index.tsx`
- `resources/js/pages/inventory/returnable-containers/movements/create.tsx`
- `resources/js/pages/inventory/returnable-containers/movements/index.tsx`
- `resources/js/pages/inventory/returnable-containers/movements/void-movement-modal.tsx`
- `resources/js/pages/inventory/returnable-containers/types/container-type-form-modal.tsx`
- `resources/js/pages/inventory/returnable-containers/types/index.tsx`
- `resources/js/pages/purchases/delivery-notes/create.tsx`
- `resources/js/pages/purchases/delivery-notes/index.tsx`
- `resources/js/pages/purchases/delivery-notes/show.tsx`
- `resources/js/pages/sales/supplier-offers/create.tsx`
- `resources/js/pages/sales/supplier-offers/edit.tsx`
- `resources/js/pages/sales/supplier-offers/index.tsx`
- `resources/js/pages/sales/supplier-offers/show.tsx`
- `resources/js/pages/sales/supplier-offers/supplier-offer-composition.tsx`
- `resources/js/pages/sales/supplier-offers/supplier-offer-form.tsx`
- `resources/js/pages/settings/components/purchases-section.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/accounting/CounterLinesEditor.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/components/accounting/EntryPreviewModal.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/accounting/RelatedAccountingEntries.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/accounting/source-account-reference.ts` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/components/active-status-filter-params.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/core/document-date-range-filter.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/core/document-date-range-params.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 10 agregados
- `resources/js/components/purchases/delivery-notes/DeliveryNoteInvoiceLinesTable.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/components/purchases/delivery-notes/PendingDeliveryNotesModal.tsx` (nuevo): 0 texto(s) quitados, 17 agregados
- `resources/js/components/purchases/delivery-notes/pending-delivery-note-selection.ts` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/components/purchases/delivery-notes/use-delivery-note-freight-lock.ts` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/components/sales/SaleInvoiceReturnableContainersSection.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/components/status-filter-params.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/admin/billing/plans/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/admin/tenants/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/banks/accounts/bank-account-confirmation.ts` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/banks/accounts/bank-account-form-modal.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/banks/accounts/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/banks/accounts/overdraft-summary.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/banks/accounts/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/banks/consignations/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/cashregister/registers/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/contacts/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/distribution/dispatches/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/distribution/presales/presale-form.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/distribution/presales/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/distribution/sales-routes/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/distribution/vehicles/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/electronic-documents/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/electronic-documents/resolutions/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/expenses/components/CounterLinesEditor.tsx` (eliminado): 10 texto(s) quitados, 0 agregados
- `resources/js/pages/expenses/index.tsx` (modificado): 1 texto(s) quitados, 2 agregados
- `resources/js/pages/expenses/movement-type.ts` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/expenses/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/expenses/source-account-reference.ts` (eliminado): 6 texto(s) quitados, 0 agregados
- `resources/js/pages/hr/configuration/index.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/hr/contratos/templates/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/disciplinary/faults/index.tsx` (nuevo): 0 texto(s) quitados, 18 agregados
- `resources/js/pages/hr/disciplinary/processes/components/stage-modals.tsx` (nuevo): 0 texto(s) quitados, 54 agregados
- `resources/js/pages/hr/disciplinary/processes/create.tsx` (nuevo): 0 texto(s) quitados, 15 agregados
- `resources/js/pages/hr/disciplinary/processes/index.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/hr/disciplinary/processes/show.tsx` (nuevo): 0 texto(s) quitados, 19 agregados
- `resources/js/pages/hr/disciplinary/shared.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/disciplinary/warnings/index.tsx` (nuevo): 0 texto(s) quitados, 22 agregados
- `resources/js/pages/hr/employees/edit.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/employees/show.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/hr/payroll/dashboard/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/electronic-payroll/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/hr/payroll/parameters/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/pay/index.tsx` (modificado): 2 texto(s) quitados, 21 agregados
- `resources/js/pages/hr/payroll/periods/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/hr/payroll/provisions/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/hr/payroll/reports/provisions-by-employee.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/income/form.tsx` (modificado): 2 texto(s) quitados, 4 agregados
- `resources/js/pages/income/index.tsx` (modificado): 4 texto(s) quitados, 2 agregados
- `resources/js/pages/income/non-caused.ts` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/income/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/adjustment-concepts/concept-form-modal.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/inventory/adjustment-concepts/index.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/inventory/adjustment-imports/show.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/inventory/adjustments/form.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/inventory/adjustments/index.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/inventory/adjustments/show.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/inventory/expiring-lots/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/returnable-containers/balances/index.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/inventory/returnable-containers/movements/create.tsx` (nuevo): 0 texto(s) quitados, 14 agregados
- `resources/js/pages/inventory/returnable-containers/movements/index.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/inventory/returnable-containers/movements/void-movement-modal.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/inventory/returnable-containers/types/container-type-form-modal.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/inventory/returnable-containers/types/index.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/products/attributes/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/promotions/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/delivery-notes/create.tsx` (nuevo): 0 texto(s) quitados, 28 agregados
- `resources/js/pages/purchases/delivery-notes/index.tsx` (nuevo): 0 texto(s) quitados, 12 agregados
- `resources/js/pages/purchases/delivery-notes/show.tsx` (nuevo): 0 texto(s) quitados, 22 agregados
- `resources/js/pages/purchases/expense-legalizations/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/purchase-invoices/create.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/purchases/purchase-invoices/edit.tsx` (modificado): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/purchases/purchase-invoices/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/purchase-returns/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/recurring-sale-invoices/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/sale-invoices/index.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/sale-invoices/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/supplier-offers/create.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/sales/supplier-offers/edit.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/sales/supplier-offers/index.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/sales/supplier-offers/show.tsx` (nuevo): 0 texto(s) quitados, 16 agregados
- `resources/js/pages/sales/supplier-offers/supplier-offer-calc.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/supplier-offers/supplier-offer-composition.tsx` (nuevo): 0 texto(s) quitados, 18 agregados
- `resources/js/pages/sales/supplier-offers/supplier-offer-form.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/settings/components/inventory-section.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/settings/components/purchases-section.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/settings/components/sales-section.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/users/invitations/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados

</details>

### Qué actualizó Claude

- Guías existentes: ninguna afectada; no se modificó ninguna guía existente.
- Índices actualizados: Productos e inventario, Compras, Ventas y Nómina y recursos humanos (nuevas opciones del menú y enlaces). Glosario: Envase retornable, Oferta de proveedor, Proceso disciplinario y Remisión de compra.
- «Disciplinario» y «Envases retornables» son grupos del menú, no funciones: quedan cubiertos por las guías de sus opciones.

Guías nuevas (`estado: borrador`, redactadas a partir del código, capturas provisionales; falta validar en Inventy):

- `productos-inventario/tipos-de-envase.md` — Inventario › Tipos de envase (4 pasos).
- `productos-inventario/movimientos-de-envases.md` — Inventario › Movimientos de envases (5 pasos).
- `productos-inventario/saldos-de-envases.md` — Inventario › Saldos de envases (2 pasos).
- `compras/remisiones-de-compra.md` — Compras › Remisiones de compra (6 pasos).
- `ventas/ofertas-de-proveedor.md` — Ventas › Ofertas de proveedor (6 pasos).
- `recursos-humanos/faltas-del-reglamento.md` — Nómina › Faltas del reglamento (4 pasos).
- `recursos-humanos/llamados-de-atencion.md` — Nómina › Llamados de atención (4 pasos).
- `recursos-humanos/procesos-disciplinarios.md` — Nómina › Procesos disciplinarios (9 pasos; pasos 6-9 con captura manual).
- `recursos-humanos/provisiones-por-empleado.md` — Nómina › Provisiones por empleado (3 pasos).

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

