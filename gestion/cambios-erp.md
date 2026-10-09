# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-09 12:51 · inventy-erp `a48c3fab..c104f45f`

Último commit: feat(accounting): reclasificación de asientos, filtros y columna Documento (#1626)

**92** archivos de interfaz cambiaron · **26** textos quitados · **2** guías afectadas.

### Guías que requieren actualización

- [ ] [contabilidad/configuracion-contable.md](../docs/contabilidad/configuracion-contable.md)
    - «Ajuste al Peso» ya no existe en Inventy
    - «Tope del ajuste al peso» ya no existe en Inventy
- [ ] [primeros-pasos/opciones-modulos.md](../docs/primeros-pasos/opciones-modulos.md)
    - «Cuenta contable de descuentos a clientes» ya no existe en Inventy
    - «Cuenta contable de descuentos a proveedores» ya no existe en Inventy
    - «Descuento máximo a clientes» ya no existe en Inventy
    - «Descuento máximo a proveedores» ya no existe en Inventy

### Cambios en el menú

- ➕ Conceptos de ajuste de pagos
- ➕ Liquidación mano de obra
- ➕ Rentabilidad
- ➕ Tablero
- ➕ Técnicos

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/accounting/entries/reclassify.tsx`
- `resources/js/pages/accounting/entries/revision-history.tsx`
- `resources/js/pages/income/components/IncomeAdjustmentsModal.tsx`
- `resources/js/pages/receivables/adjustment-concepts/concept-form-modal.tsx`
- `resources/js/pages/receivables/adjustment-concepts/index.tsx`
- `resources/js/pages/workshop/dashboard/components/received-delivered-chart.tsx`
- `resources/js/pages/workshop/dashboard/components/workshop-capacity-modal.tsx`
- `resources/js/pages/workshop/dashboard/index.tsx`
- `resources/js/pages/workshop/orders/components/service-order-documents-section.tsx`
- `resources/js/pages/workshop/orders/components/service-order-link-document-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-notes-section.tsx`
- `resources/js/pages/workshop/orders/components/service-order-photos-section.tsx`
- `resources/js/pages/workshop/orders/components/service-order-quote-authorization-modal.tsx`
- `resources/js/pages/workshop/orders/components/service-order-tasks-section.tsx`
- `resources/js/pages/workshop/reports/labor-settlement/index.tsx`
- `resources/js/pages/workshop/reports/profitability/index.tsx`
- `resources/js/pages/workshop/technicians/form.tsx`
- `resources/js/pages/workshop/technicians/index.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/components/payment-adjustments/PaymentAdjustmentsModal.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/components/payment-adjustments/adjustment-allocation.ts` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/components/sales/SaleItemsTable.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/components/sales/advance-allocation-modal.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/workshop/service-order-invoice-payments.ts` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/workshop/service-order-profitability.ts` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/components/workshop/technician-labor-rate.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/accounting/entries/index.tsx` (modificado): 2 texto(s) quitados, 8 agregados
- `resources/js/pages/accounting/entries/reclassify.tsx` (nuevo): 0 texto(s) quitados, 14 agregados
- `resources/js/pages/accounting/entries/revision-history.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/accounting/entries/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/accounting/reports/journal-entry-report.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/accounting/settings.tsx` (modificado): 3 texto(s) quitados, 0 agregados
- `resources/js/pages/expenses/components/ExpenseAllocationsTable.tsx` (modificado): 2 texto(s) quitados, 1 agregados
- `resources/js/pages/expenses/components/ExpenseWithholdingsModal.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/income/components/IncomeAllocationsTable.tsx` (modificado): 2 texto(s) quitados, 1 agregados
- `resources/js/pages/income/components/IncomeWithholdingsModal.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/movements/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/receivables/adjustment-concepts/concept-form-modal.tsx` (nuevo): 0 texto(s) quitados, 17 agregados
- `resources/js/pages/receivables/adjustment-concepts/index.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/settings/components/module-detail-panel.tsx` (modificado): 1 texto(s) quitados, 0 agregados
- `resources/js/pages/settings/components/receivables-section.tsx` (eliminado): 9 texto(s) quitados, 0 agregados
- `resources/js/pages/treasury/money-transfers/create.tsx` (modificado): 1 texto(s) quitados, 3 agregados
- `resources/js/pages/workshop/dashboard/components/workshop-capacity-modal.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/dashboard/index.tsx` (nuevo): 0 texto(s) quitados, 21 agregados
- `resources/js/pages/workshop/orders/components/service-order-documents-section.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/workshop/orders/components/service-order-invoice-modal.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/workshop/orders/components/service-order-link-document-modal.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/workshop/orders/components/service-order-notes-section.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/workshop/orders/components/service-order-photos-section.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/workshop/orders/components/service-order-quote-authorization-modal.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/workshop/orders/components/service-order-tasks-section.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/workshop/orders/show.tsx` (modificado): 4 texto(s) quitados, 8 agregados
- `resources/js/pages/workshop/reports/labor-settlement/index.tsx` (nuevo): 0 texto(s) quitados, 16 agregados
- `resources/js/pages/workshop/reports/profitability/index.tsx` (nuevo): 0 texto(s) quitados, 16 agregados
- `resources/js/pages/workshop/technicians/form.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/workshop/technicians/index.tsx` (nuevo): 0 texto(s) quitados, 7 agregados

</details>

### Qué actualizó Claude

- `contabilidad/configuracion-contable.md`: se quitó el paso 6 (**Ajuste al Peso** y **Tope del ajuste al peso** ya no están en la pantalla) y se agregó un aviso que lleva a <span class="ruta">Tesorería › Cartera › Conceptos de ajuste de pagos</span>; recorrido de captura sin el paso 6. Verificada en código → `pendiente-validacion`. La imagen `paso-6.webp` quedó sin uso (no se borró).
- `primeros-pasos/opciones-modulos.md`: la sección **Cartera** ya no existe en Configuración › Módulos; se reemplazó la tabla por la remisión a los conceptos **Descuento pronto pago clientes** / **proveedores**. Verificada en código → `pendiente-validacion`.
- `contabilidad/como-funciona.md` (no la marcó el detector): la tabla de cuentas ahora envía el ajuste al peso y los descuentos por pronto pago a Conceptos de ajuste de pagos.
- `glosario.md`: nuevos términos **Ajuste al peso**, **Concepto de ajuste de pagos** y **Técnico**.

Guías nuevas (`borrador`, con capturas provisionales):

- [finanzas/conceptos-ajuste-pagos.md](../docs/finanzas/conceptos-ajuste-pagos.md) — Conceptos de ajuste de pagos
- [taller/crear-tecnicos.md](../docs/taller/crear-tecnicos.md) — Técnicos
- [taller/tablero.md](../docs/taller/tablero.md) — Tablero
- [taller/rentabilidad.md](../docs/taller/rentabilidad.md) — Rentabilidad
- [taller/liquidacion-mano-de-obra.md](../docs/taller/liquidacion-mano-de-obra.md) — Liquidación mano de obra
- Sección nueva **Taller** (`taller/index.md`) en el menú del sitio.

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

