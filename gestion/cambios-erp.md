# Cambios de Inventy ERP que afectan el Centro de Ayuda

> Generado por `scripts/sync_erp.py` después de cada `git pull` en inventy-erp. Lo más reciente, arriba.

## 2026-10-14 12:30 · inventy-erp `7d2e7812..2e81385d`

Último commit: feat(sales): crear factura de venta desde la ficha del cliente (#1664)

**81** archivos de interfaz cambiaron · **33** textos quitados · **2** guías afectadas.

### Guías que requieren actualización

- [ ] [primeros-pasos/pantalla-principal.md](../docs/primeros-pasos/pantalla-principal.md)
    - «Buscar en el menú…» ya no existe en Inventy → posible reemplazo: «Buscar en el menú, clientes, proveedores o empleados…»
- [ ] [ventas/listas-de-precios.md](../docs/ventas/listas-de-precios.md)
    - «Permitir cambiar la lista de precios desde la venta POS» ya no existe en Inventy

### Cambios en el menú

- ➕ Movimientos de clientes
- ➕ Movimientos de proveedores
- ➕ Registro de actividad

### Pantallas nuevas (revisar si necesitan guía)

- `resources/js/pages/admin/activity-log/index.tsx`
- `resources/js/pages/cashregister/registers/cash-register-discrepancy-fields.tsx`
- `resources/js/pages/cashregister/registers/cash-register-fields.tsx`
- `resources/js/pages/cashregister/registers/cash-register-form-page.tsx`
- `resources/js/pages/cashregister/registers/create.tsx`
- `resources/js/pages/cashregister/registers/edit.tsx`
- `resources/js/pages/purchases/report/supplier-movements/index.tsx`
- `resources/js/pages/sales/report/customer-movements/index.tsx`
- `resources/js/pages/users/activity-log/index.tsx`

<details><summary>Archivos con cambios de texto</summary>

- `resources/js/components/app-admin-sidebar.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/contacts/contact-movements-filters.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/components/contacts/contact-movements-report.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/components/item-imports/import-preview-table.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/components/navigation/command-palette.tsx` (modificado): 1 texto(s) quitados, 1 agregados
- `resources/js/components/navigation/navigation-registry.ts` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/components/workshop/CustomerVehicleSelectWithActions.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/components/zoomable-image.tsx` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/admin/activity-log/index.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/admin/tenants/users/index.tsx` (modificado): 2 texto(s) quitados, 10 agregados
- `resources/js/pages/cashregister/registers/cash-register-discrepancy-fields.tsx` (nuevo): 0 texto(s) quitados, 10 agregados
- `resources/js/pages/cashregister/registers/cash-register-fields.tsx` (nuevo): 0 texto(s) quitados, 18 agregados
- `resources/js/pages/cashregister/registers/cash-register-form-modal.tsx` (modificado): 16 texto(s) quitados, 0 agregados
- `resources/js/pages/cashregister/registers/cash-register-form-page.tsx` (nuevo): 0 texto(s) quitados, 6 agregados
- `resources/js/pages/expenses/components/ExpenseWithholdingsModal.tsx` (modificado): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/expenses/movement-type.ts` (modificado): 0 texto(s) quitados, 3 agregados
- `resources/js/pages/income/components/IncomeWithholdingsModal.tsx` (modificado): 0 texto(s) quitados, 7 agregados
- `resources/js/pages/inventory/returnable-containers/balances/index.tsx` (modificado): 2 texto(s) quitados, 3 agregados
- `resources/js/pages/inventory/returnable-containers/movements/create.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/products/create.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/products/edit.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/purchases/delivery-notes/create.tsx` (modificado): 1 texto(s) quitados, 3 agregados
- `resources/js/pages/purchases/delivery-notes/show.tsx` (modificado): 3 texto(s) quitados, 2 agregados
- `resources/js/pages/purchases/purchase-invoices/edit.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/purchases/report/supplier-movements/index.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/receivables/customer-imports/show.tsx` (modificado): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-credit-notes/CustomerCreditNoteForm.tsx` (modificado): 1 texto(s) quitados, 10 agregados
- `resources/js/pages/sales/customer-credit-notes/external-invoice.ts` (nuevo): 0 texto(s) quitados, 1 agregados
- `resources/js/pages/sales/customer-credit-notes/show.tsx` (modificado): 5 texto(s) quitados, 16 agregados
- `resources/js/pages/sales/customers/show.tsx` (modificado): 1 texto(s) quitados, 5 agregados
- `resources/js/pages/sales/report/customer-movements/index.tsx` (nuevo): 0 texto(s) quitados, 5 agregados
- `resources/js/pages/sales/sale-invoices/show.tsx` (modificado): 0 texto(s) quitados, 2 agregados
- `resources/js/pages/users/activity-log/index.tsx` (nuevo): 0 texto(s) quitados, 8 agregados
- `resources/js/pages/workshop/technicians/form.tsx` (modificado): 1 texto(s) quitados, 0 agregados
- `resources/js/pages/workshop/vehicles/components/vehicle-form-fields.tsx` (modificado): 0 texto(s) quitados, 2 agregados

</details>

### Qué actualizó Claude

- [primeros-pasos/pantalla-principal.md](../docs/primeros-pasos/pantalla-principal.md): el buscador <kbd>Ctrl</kbd> + <kbd>K</kbd> ahora se llama **Buscar en el menú, clientes, proveedores o empleados…** y muestra un grupo **Contactos**; se agregó **Registro de actividad** al menú Configuración. Recorrido actualizado. **Verificada en el código** → `pendiente-validacion`.
- [ventas/listas-de-precios.md](../docs/ventas/listas-de-precios.md): la casilla **Permitir cambiar la lista de precios desde la venta POS** sigue igual (el detector la marcó porque cambió de archivo), pero **Editar** caja ya no abre una ventana: abre una página completa con la sección **Información general**. Se ajustó el paso 7 y su recorrido. **Verificada en el código** → `pendiente-validacion`.
- Ojo, sin cambios (fuera de las guías afectadas): [pos/crear-caja.md](../docs/pos/crear-caja.md) y su recorrido (`pos-crear-caja.yaml`, y también `contabilidad-como-funciona.yaml`) todavía describen la ventana **Nueva caja**. Ahora es una página con las secciones **Información general**, **Contabilidad**, **Efectivo** y **Parámetros de descuadre de caja**, y el botón **Crear caja**. Hay que revisarlas.

Guías nuevas (`borrador`, con capturas provisionales):

- [ventas/movimientos-de-clientes.md](../docs/ventas/movimientos-de-clientes.md): <span class="ruta">Ventas › Reportes › Movimientos de clientes</span>
- [compras/movimientos-de-proveedores.md](../docs/compras/movimientos-de-proveedores.md): <span class="ruta">Compras › Reportes › Movimientos de proveedores</span>
- [primeros-pasos/registro-de-actividad.md](../docs/primeros-pasos/registro-de-actividad.md): <span class="ruta">Configuración › Accesos › Registro de actividad</span> (no tiene guía el **Registro de actividad** del panel de administración interno de Inventy, porque no es para el usuario final)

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

