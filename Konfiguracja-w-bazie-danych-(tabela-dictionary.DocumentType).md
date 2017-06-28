# Konfiguracja w bazie danych (tabela dictionary.DocumentType)
Ten słownik można edytować z poziomu interfejsu graficznego jako Administracja->Słowniki->Typ dokumentu.

Najważniejsze kolumny to documentCategory i xmlOptions.
DocumentCategory określa kategorię typu dokumentu, tj.:
 
Sprzedażowe - 0,Magazynowe - 1,Zakupowe - 2,Rezerwacja - 3,Zamówienie - 4,Korekta sprzedaży - 5,Korekta zakupu - 6,Korekta dok. magazynowych rozchodowych - 7,Korekta dok. magazynowych przychodowych - 8,Finansowe - 9

Kolumna xmlOptions to konfiguracje specyficzne dla danej kategorii dokumentów (choć wiele opcji występuje w wielu kategoriach równocześnie).

W nodzie **/root/commercialDocument** (lub dla innych kategorii będzie to **/root/warehouseDocument** lub **/root/financialDocument**) są atrybuty określające zachowanie dokumentu i jego reguły walidacyjne.


Atrybuty:
 * 	**defaultPrintProfile** – określa domyślny profil wydruku dla dokumentu
 * 	**calculationType **– dozwolone wartości to net, gross. Określa czy dokument ma być liczony od netto czy od brutto
 * 	**allowCalculationTypeChange** – określa czy dozwolona jest zmiana typu liczenia indywidualnie dla wystawianego dokumentu. Wartości (true/false)
 * 	**summationType** – typ sumowania. Dozwolone wartości to vatrates i lines.
 * 	**allowOtherCurrencies** – określa czy dokument można wystawić w innej walucie niż systemowa. Wartości (true/false)
 * 	**allowMultiplePositions** – określa czy na dokumencie może znajdować się więcej niż 1 pozycja. Wartości (true/false)
 * 	**contractorOptionality** – określa czy na dokumencie może być kontrahent (wartość optional), nie może być kontrahenta (wartość forbidden) lub że kontrahent jest wymuszony na dokumencie (wartość mandatory).
 * 	**allowIssuingPersonChange** – określa czy można zmienić osobę wystawiającą dokument. Wartości (true/false)
 * 	**warehouseDirection** – określa kierunek ruchu towaru względem magazynu. Dozwolone wartości to income (przychód), outcome (rozchód), incomeShift (przesunięcie międzymagazynowe przychodowe), outcomeShift (przesunięcie międzymagazynowe rozchodowe).
 * 	**automaticCostCorrectionTemplate** – szablon dokumentu dla generowanej korekty kosztu podczas tworzenia korekty przychodu (która to powoduje wygenerowanie korekty kosztu dla swoich rozchodów)
 * 	**financialDirection** – kierunek ruchu finansów względem kasy. Dozwolone wartości to outcome i income

Wewnątrz xml’a występują również pozagnieżdżane node’y z kolekcjami <id>…</id>. Określają one zazwyczaj dozwolone podzbiory z określonej dziedziny atrybutów, cech dokumentów, form płatności. Analogicznie jak w przypadku powyższych atrybutów – jeżeli w jakiejś kategorii nie występuje w ogóle jakaś kolekcja, to znaczy że po prostu ta kolekcja nie jest do tej kategorii dokumentów.

 * 	**documentFeatures** – określa dozwolone cechy dokumentów
 * 	**paymentMethods** – określa dozwolone formy płatności, jakie mogą wystąpić na dokumencie
 * 	**issueOptions** – to są dozwolone opcje, jakie mogą zostać być wykonane na dokumencie podczas jego wystawiania. Dodanie lub usunięcie node’a tutaj skutkuje dodaniem/usunięciem checkboxów w panelu zaawansowanym w zakładce Opcje
 * 	**bindableDocuments** – określa id dokumentów, które można wiązać przy pomocy spinacza
 * 	**basicAttributes** – określa dozwolone atrybuty podstawowe, które mogą zostać wypełnione w zakładce Szczegóły w panelu zaawansowanym
 * 	**additionalAttributes** – określa dozwolone atrybuty, które mogą zostać wypełnione w zakładce Atrybuty w panelu zaawansowanym
 * 	**correctiveDocuments** – określa szablony dokumentów, którymi można korygować bieżący dokument
 * 	**derivedDocuments** – w przypadku rezerwacji/zamówienia określa szablony, którymi można realizować rezerwacje/zamówienia

Struktura xmlOptions dla danego typu dokumentu wygląda mniej więcej tak:

`````````<root>
  <commercialDocument defaultPrintProfile="defaultSalesDocumentPdf" defaultTextPrintProfile="defaultSalesDocumentText" calculationType="net" allowCalculationTypeChange="true" summationType="vatrates" allowOtherCurrencies="false" allowMultiplePositions="true" contractorOptionality="mandatory" allowIssuingPersonChange="false" automaticPrint="text" exportable="defaultSalesDocumentExport" beforeSystemStartWhCorrectionTemplate="externalOutcome-" contractorAttributesShownNumber="3" contractorAttributeMaxVisibleLength="45">
    <documentFeatures />
    <paymentMethods>
      <id>66B4A96A-511D-49F8-ABAB-6DEE34AC3D0D</id>
      <id>5160D407-C3CB-4AB3-8B52-FF3035A41DAF</id>
      <id>71D7BB6A-8C4F-4803-B4EA-0D8165955C83</id>
    </paymentMethods>
    <issueOptions>
      <generateDocument method="outcomeFromSales" labelKey="documents.options.outcomeFromSales" selected="1" />
      <generateDocument method="financialFromCommercial" labelKey="documents.options.financialFromCommercial" selected="1" />
    </issueOptions>
    <bindableDocuments>
      <warehouseDocument typeId="1AB89244-413F-4296-B623-B326803DB3C8" />
    </bindableDocuments>
    <basicAttributes>
      <attribute name="Attribute_StatusSales" />
    </basicAttributes>
    <additionalAttributes />
    <correctiveDocuments>
      <commercialDocument template="correctiveSalesInvoice" />
    </correctiveDocuments>
    <relatedDocumentsToPrint>
      <symbol>WZ</symbol>
      <symbol>WZk</symbol>
      <symbol>PZ</symbol>
      <symbol>PZk</symbol>
      <symbol>KP</symbol>
      <symbol>KW</symbol>
    </relatedDocumentsToPrint>
    <documentTemplateChange>
      <template>bill</template>
      <template>invoice</template>
    </documentTemplateChange>
  </commercialDocument>
</root>

