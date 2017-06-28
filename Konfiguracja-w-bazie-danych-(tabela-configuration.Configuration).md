# Konfiguracja w bazie danych (tabela configuration.Configuration)

Zasada działania tabeli:
Tabela przechowuje wartości w postaci klucz->wartość. Klucze, pomimo, iż są spłaszczone względem tabeli to są pogrupowane kropkami w strukturę drzewiastą (ma to znaczenie tylko informacyjne, żeby łatwiej było się połapać gdzie, czego szukać).
Istnieje hierarchia dziedziczenia każdego z wpisów. Każdy wpis może obowiązywać na następujących poziomach:
- System (dla wszystkich, null w companyContractorId, branchId, userProfileId, workstationId, applicationId)
- Company (dla firma, companyContractorId = ID Firmy)
- Branch (dla oddziału, branchId = ID oddziału)
- UserProfile (dla wybranego profilu użytkownika )
- Workstation (dla stacji roboczej)
- ApplicationUser (dla konkretnego użytkownika).


Poziom system ma wszystkie kolumny ustawione na NULL. Company ma tylko companyId NIE null, a reszta NULL. Branch ma tylko branchId wypełnione, a reszta NULL, itd.

Dla każdego użytkownika, który chce coś odczytać z konfiguracji szukane są wpisy w kolejności od najbardziej wyspecjalizowanej (ApplicationUser) do poziomu SYSTEM. W ten sposób konfigurację można przesłaniać dla różnej grupy osób.

Na chwile obecną funkcja przesłaniania konfiguracji działa tylko dla poziomu System i ApplicationUser.

Wartości konfiguracji trzymane są albo w kolumnie textValue albo w xmlValue w zależności od tego, jakim typem jest wartość. 

Opis kluczy (wybranych, tych ważniejszych):
 * communication.databaseId - id bazy (databaseId), wartość konieczna dla komunikacji z innymi oddziałami
 * contractors.enforceGroupMembership – wymusza przy zatwierdzaniu każdego kontrahenta przypisanie do jakiejś grupy
 * contractors.group – definicja drzewka grup kontrahentów
 * devices.printers.fiscal – konfiguracja drukarki fiskalnej (najważniejsze ustawienie tutaj to model drukarki i port)
 * document.defaults.issuePlaceId – id domyślnego miejsca wystawienia dla nowo wystawianych dokumentów
 * document.defaults.issuerId – id kontrahenta, który domyślnie będzie wystawcą dla dokumentów
 * document.defaults.systemCurrencyId – id waluty systemowej
 * document.labels.paymentForDocument – label, który jest wstawiany w opis płatności dla dokumentów finansowych generowanych automatycznie z dokumentów handlowych. Słowo [fullNumber] jest zamieniane na pełny nr dok. handlowego
 * items.enforceGroupMembership – wymusza przy zatwierdzaniu każdego towaru przypisanie do jakiejś grupy
 * items.group – definicja drzewka grup towarowych
 * printing.profiles.* - profile wydruków dla różnych typów dokumentów
 * printing.transformations.{LANG}.{FORMAT}.* - transformaty dla {LANG} wersji językowej dla {FORMAT} formatu wynikowego
 * services.printService.address – URL do usługi tworzącej wydruki
 * services.repositoryService.address – URL do usługi będącej cache’m repozytorium
 * system.isHeadquarter – ustawienie mówiące czy jesteśmy centralą czy nie (true/false)
 * templates.{DOCUMENT_TYPE}.* - szablony nowych dokumentów. Szablon to nic innego jak częściowo wypełniony dokument. {DOCUMENT_TYPE} oznacza typ dokumentu, np. CommercialDocument, WarehouseDocument, FinancialDocument. Szablon dokumentu to jest nazwa występująca zamiast znaku *
 * templates.documentRemarks – szablony uwag, które można wstawić do dokumentu
 * finance.requestForPaymentPrintProfile – nazwa profilu wydruku (bez prefiksu printing.profiles.) używanego do wydruku ponagleń z poziomu zestawienia rozliczenia struktura; brak tego klucza powoduje ukrycie przycisku do wydruku ponagleń

Lista kluczy:
 * 	accounting.branch.symbol
 * 	accounting.codeContractor
 * 	accounting.contractorAccounting
 * 	accounting.export.externalSystemName
 * 	accounting.export.xmlWrapperTemplate
 * 	accounting.exportService.address
 * 	accounting.externalMapping.AnonymousAcronym
 * 	accounting.externalMapping.DocumentType
 * 	accounting.externalMapping.DocumentTypeAbbreviation
 * 	accounting.externalMapping.FinancialRegister
 * 	accounting.externalMapping.PaymentForm
 * 	accounting.externalMapping.PaymentRegister
 * 	accounting.externalMapping.Rule
 * 	accounting.externalMapping.VatRate
 * 	accounting.propertyFinancialDocument
 * 	accounting.propertyStatusSales
 * 	accounting.warehouse.branch.analytics
 * 	availableLanguages
 * 	b2b.document.reservationDocumentTemplate
 * 	communication.databaseId
 * 	communication.validation.schema
 * 	contractors.allowOneGroupMembership
 * 	contractors.enforceGroupMembership
 * 	contractors.group
 * 	devices.printers.fiscal
 * 	devices.printers.text
 * 	devices.printers.text
 * 	diagnostics.searchTestParams
 * 	dictionaries.metaData.vatRates
 * 	Dictionary
 * 	Dictionary.configuration
 * 	document.defaults.issuePlaceId
 * 	document.defaults.issuerId
 * 	document.defaults.numberSettingId
 * 	document.defaults.systemCurrencyId
 * 	document.discountSlider
 * 	document.externalSystemOrderPrices.address
 * 	document.externalSystemOrderPrices.contractorCode
 * 	document.externalSystemOrderPrices.enabled
 * 	document.financial.onePositionDocuments
 * 	document.labels.paymentForDocument
 * 	document.operations.isImportOperationEnabled
 * 	document.outcomeShiftOrderTemplate
 * 	document.remoteOrderSendingEnabled
 * 	document.sequentialNumberLong
 * 	document.validation.blockInvaluatedOutcomes
 * 	document.validation.minimalProfitMargin
 * 	document.validation.minimalProfitMargin
 * 	document.validation.onCommitDocumentCustomValidationProcedure
 * 	document.validation.preventDocumentCorrectionBeforeSystemStart
 * 	finance.showExternalPayments
 * 	finance.showNonLocalPayments
 * 	import.itemPrices
 * 	items.allowOneGroupMembership
 * 	items.enforceGroupMembership
 * 	items.group
 * 	itemsSet.set1
 * 	itemsSet1.set1
 * 	mail.configuration
 * 	menuItemsArray
 * 	permissions.profiles.accounting
 * 	permissions.profiles.administrator
 * 	permissions.profiles.b2badministrator
 * 	permissions.profiles.b2buser
 * 	permissions.profiles.branch
 * 	permissions.profiles.sales
 * 	permissions.profiles.user
 * 	permissions.structure
 * 	permissions.superUserProfiles
 * 	permissions.superUserStructure
 * 	permissions.template
 * 	printing.profiles.altSalesDocumentText
 * 	printing.profiles.defaultBankReportPdf
 * 	printing.transformations.wordValueLanguage.pl
 * 	printing.transformations.xml.noTransform
 * 	processes.complaintProtocol
 * 	processes.productionOrder
 * 	processes.salesOrder
 * 	processes.serviceOrder
 * 	reports.definition
 * 	reports.reports
 * 	salesLock.allowCashPayment
 * 	salesLock.isSalesLockEnabled
 * 	salesLock.maxDebtAmount
 * 	salesLock.maxDocumentDebtAmount
 * 	salesLock.maxOverdueDays
 * 	services.printService.address
 * 	services.repositoryService.address
 * 	system.archivizationTemplate
 * 	system.backupPath
 * 	system.challengeCodeLocks
 * 	system.globalSqlCommandTimeout
 * 	system.isHeadquarter
 * 	system.profiles_
 * 	system.startDate
 * 	system.taskManagerRequestTimeout
 * 	system.taskManagerSqlCommandTimeout
 * 	templates.CommercialDocument.bill
 * 	templates.CommercialDocument.billInvoice
 * 	templates.WarehouseDocument.outcomeShift
 * 	ui.cardProd
 * 	ui.cart
 * 	ui.cart
 * 	ui.contractors.forms.contractor
 * 	ui.contractors.groups.attributes
 * 	ui.contractors.lists.contractors
 * 	ui.contractors.lists.contractorSearchEditor
 * 	ui.dashboard
 * 	ui.documents.lists.purchase
 * 	ui.documents.lists.sales
 * 	ui.documents.lists.warehouse
 * 	ui.items.forms.item
 * 	ui.items.groups.attributes
 * 	ui.items.lists.items
 * 	ui.items.lists.itemSearchEditor
 * 	ui.menu
 * 	ui.service.lists.serviceDocuments
 * 	ui.templates.documentRemarks
 * 	warehouse.isWmsEnabled
 * 	warehouse.warehouseMap
