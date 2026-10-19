# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-19 16:59 · inventy-erp `2e81385d..785e7aeb`

Último commit: feat(core): allow assigning an existing user as administrator when registering a company (#1704)

**139** archivos de interfaz cambiaron · **30** textos quitados · **0** guías afectadas.

### Cambios en el menú

- ➕ CRM
- ➕ Embudos
- ➕ Mapa de vendedores
- ➕ Mis tareas
- ➕ Notas débito
- ➕ Oportunidades
- ➕ Prospectos
- ➕ Ventas por vendedor

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/crm/contacts/show.tsx`
- `resources/js/pages/crm/dashboard/index.tsx`
- `resources/js/pages/crm/deals/components/deal-card.tsx`
- `resources/js/pages/crm/deals/components/deal-form.tsx`
- `resources/js/pages/crm/deals/components/deal-quote-section.tsx`
- `resources/js/pages/crm/deals/components/lose-deal-modal.tsx`
- `resources/js/pages/crm/deals/create.tsx`
- `resources/js/pages/crm/deals/edit.tsx`
- `resources/js/pages/crm/deals/index.tsx`
- `resources/js/pages/crm/deals/show.tsx`
- `resources/js/pages/crm/leads/components/convert-lead-modal.tsx`
- `resources/js/pages/crm/leads/components/lead-bulk-bar.tsx`
- `resources/js/pages/crm/leads/components/lead-form.tsx`
- `resources/js/pages/crm/leads/create.tsx`
- `resources/js/pages/crm/leads/edit.tsx`
- `resources/js/pages/crm/leads/imports/create.tsx`
- `resources/js/pages/crm/leads/imports/show.tsx`
- `resources/js/pages/crm/leads/index.tsx`
- `resources/js/pages/crm/leads/show.tsx`
- `resources/js/pages/crm/loss-reasons/index.tsx`
- `resources/js/pages/crm/pipelines/index.tsx`
- `resources/js/pages/crm/pipelines/show.tsx`
- `resources/js/pages/crm/reports/activities.tsx`
- `resources/js/pages/crm/reports/forecast.tsx`
- `resources/js/pages/crm/reports/funnel.tsx`
- `resources/js/pages/crm/reports/won-lost.tsx`
- `resources/js/pages/crm/tasks/index.tsx`
- `resources/js/pages/distribution/seller-map/index.tsx`
- `resources/js/pages/distribution/seller-map/seller-map-canvas.tsx`
- `resources/js/pages/hr/payroll/pila/components/PilaPaymentModals.tsx`
- `resources/js/pages/income/components/DisbursementDeductionsPanel.tsx`
- `resources/js/pages/production/novelties/annul-novelty-modal.tsx`
- `resources/js/pages/production/novelties/concept-select-with-actions.tsx`
- `resources/js/pages/production/novelties/create.tsx`
- `resources/js/pages/production/novelties/index.tsx`
- `resources/js/pages/production/novelties/show.tsx`
- `resources/js/pages/sales/customer-debit-notes/CustomerDebitNoteForm.tsx`
- `resources/js/pages/sales/customer-debit-notes/create.tsx`
- `resources/js/pages/sales/customer-debit-notes/edit.tsx`
- `resources/js/pages/sales/customer-debit-notes/index.tsx`
- `resources/js/pages/sales/customer-debit-notes/show.tsx`
- `resources/js/pages/sales/report/sellers/index.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/crm/activity-form-modal.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/crm/activity-timeline.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/components/crm/next-activity-label.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/crm/report-toolbar.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/components/electronic-documents/electronic-document-reference.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/components/kanban/kanban-board.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/components/kanban/kanban-state.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 5 agregados
- `resources/js/components/preline/option-with-invoice.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/production/cascade-stage-tree.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/production/find-production-novelty-modal.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/components/purchases/ItemSelectWithActions.tsx` (modificado): 2 texto(s) quitados, 1 agregados
- `resources/js/components/purchases/LegalizationLinesTable.tsx` (modificado): 3 texto(s) quitados, 1 agregados
- `resources/js/components/sales/returns/SaleReturnRefundSection.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/accounting/settings.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/admin/tenants/create.tsx` (modificado): 1 texto(s) quitados, 4 agregados
- `resources/js/pages/contacts/show.tsx` (modificado): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/crm/contacts/show.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/crm/dashboard/index.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/crm/deals/components/deal-form.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/crm/deals/components/deal-quote-section.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/crm/deals/components/lose-deal-modal.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/crm/deals/create.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/crm/deals/edit.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/crm/deals/index.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/crm/deals/show.tsx` (nuevo): 0 texto(s) quitados, 12 agregados
- `resources/js/pages/crm/leads/components/convert-lead-modal.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/crm/leads/components/lead-bulk-bar.tsx` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/crm/leads/components/lead-form.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/crm/leads/create.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/crm/leads/edit.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/crm/leads/imports/create.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/crm/leads/imports/show.tsx` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/crm/leads/index.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/crm/leads/show.tsx` (nuevo): 0 texto(s) quitados, 9 agregados
- `resources/js/pages/crm/loss-reasons/index.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/crm/pipelines/index.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/crm/pipelines/show.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/crm/reports/activities.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/crm/reports/forecast.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/crm/reports/funnel.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/crm/reports/won-lost.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/crm/tasks/index.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/distribution/seller-map/index.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/distribution/seller-map/seller-map-utils.ts` (nuevo): 0 texto(s) quitados, 4 agregados
- `resources/js/pages/electronic-documents/index.tsx` (modificado): 1 texto(s) quitados, 7 agregados
- `resources/js/pages/expenses/movement-type.ts` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/employees/create.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/concept-accounts/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/liquidaciones/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/periods/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/hr/payroll/pila/components/PilaPaymentModals.tsx` (nuevo): 0 texto(s) quitados, 13 agregados
- `resources/js/pages/hr/payroll/pila/create.tsx` (modificado): 3 texto(s) quitados, 6 agregados
- `resources/js/pages/hr/payroll/pila/show.tsx` (modificado): 4 texto(s) quitados, 13 agregados
- `resources/js/pages/hr/payroll/provisions/provision-totals.ts` (nuevo): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/hr/payroll/provisions/show.tsx` (modificado): 1 texto(s) quitados, 2 agregados
- `resources/js/pages/income/ally-income.ts` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/income/components/AllyIncomeDocumentsTables.tsx` (modificado): 4 texto(s) quitados, 8 agregados
- `resources/js/pages/income/components/DisbursementDeductionsPanel.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/income/form.tsx` (modificado): 3 texto(s) quitados, 2 agregados
- `resources/js/pages/income/show.tsx` (modificado): 6 texto(s) quitados, 0 agregados
- `resources/js/pages/inventory/reports/kardex.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/stocks/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/inventory/stocks/stock-filters.ts` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/payment-allies/payment-ally-form-modal.tsx` (modificado): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/production/novelties/annul-novelty-modal.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/production/novelties/concept-select-with-actions.tsx` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/production/novelties/create.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/production/novelties/index.tsx` (nuevo): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/production/novelties/novelty-lines.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/production/novelties/show.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/production/productions/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/production/productions/show.tsx` (modificado): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/production/recipes/form.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/production/recipes/show.tsx` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/purchases/expense-legalizations/LegalizationForm.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/purchase-invoices/show.tsx` (modificado): 1 texto(s) quitados, 0 agregados
- `resources/js/pages/purchases/purchase-returns/create.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-credit-notes/show.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-debit-notes/CustomerDebitNoteForm.tsx` (nuevo): 0 texto(s) quitados, 24 agregados
- `resources/js/pages/sales/customer-debit-notes/create.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-debit-notes/debit-note-form.ts` (nuevo): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/sales/customer-debit-notes/index.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/sales/customer-debit-notes/show.tsx` (nuevo): 0 texto(s) quitados, 27 agregados
- `resources/js/pages/sales/report/products/index.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/report/sellers/index.tsx` (nuevo): 0 texto(s) quitados, 11 agregados
- `resources/js/pages/sales/returns/create.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/sale-invoices/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/users/index.tsx` (modificado): 0 texto(s) quitados, 2 agregados

</details>

### Qué actualizó Claude

Guías existentes: ninguna afectada por esta versión; no se modificó ninguna guía publicada ni su recorrido. No hay opciones quitadas del menú.

Guías nuevas (`estado: borrador`, redactadas desde el código, con capturas provisionales y recorrido en `scripts/capturas/guias/`):

- `docs/crm/index.md`: portada del módulo CRM (Tablero, Prospectos, Oportunidades, Mis tareas, Reportes, Embudos).
- `docs/crm/crear-prospecto.md` (**Prospectos**): 5 pasos.
- `docs/crm/crear-oportunidad.md` (**Oportunidades**): 7 pasos, con cambio de etapa y cierre Ganada/Perdida.
- `docs/crm/mis-tareas.md` (**Mis tareas**): 5 pasos, desde **Nueva actividad** hasta **Completar**.
- `docs/crm/configurar-embudos.md` (**Embudos**): 6 pasos, embudo y etapas.
- `docs/ventas/nota-debito.md` (**Notas débito**): 5 pasos; pendiente confirmar en qué casos no se permite **Enviar a la DIAN**.
- `docs/ventas/ventas-por-vendedor.md` (**Ventas por vendedor**): 4 pasos.
- `docs/distribucion/mapa-de-vendedores.md` (**Mapa de vendedores**): 4 pasos; pendiente confirmar que la ubicación la envía la app móvil.

Además: entradas nuevas en el glosario (Embudo, Nota débito, Oportunidad, Prospecto), enlaces desde `ventas/index.md` y `distribucion/index.md`, y sección CRM en el `nav`. **CRM** es el módulo, no una opción aparte (lo cubre la portada). Fuera del alcance de `menu_nuevo`: **Producción › Novedades**, **Nómina › Planilla Pila** y **CRM › Reportes**, que también son nuevas en el menú y aún no tienen guía.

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

