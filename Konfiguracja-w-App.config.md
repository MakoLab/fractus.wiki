# Konfiguracja w App.config

W katalogu gdzie jest zainstalowany Fractus znajdziemy plik Web.config . W pliku tym pliku do ustawienia są takie node’y xmlowe:

- **/configuration/fractusKernel**
 * 	**kernel/@mode** – dozwolone wartości: web, desktop. Przełącza jądro w tryb do pracy, jako wersja online lub offline
 * 	**kernel/@journal** – ustala tryb logowania do dziennika. Dozwolone wartości to extended, simple. W trybie simple są logowane tylko rodzaje operacji i guidy obiektów, których te operacje dotyczą. W trybie extended zapisywany jest również xml, który przychodzi od klienta (flexa)
 * 	**session/@timeout** – określa timeout sesji w minutach. Należy pamiętać, że jest to ustawienie tyczące się tylko sesji zaimplementowanej wewnątrz fractusa. Nie ma nic wspólnego z czasem życia aplikacji na IISie.
 * 	**transaction/@forceRollback** – dozwolone wartości: true, false. Jeżeli ustawione na true to każda transakcja zostanie zrollbackowana wiec w konsekwencji do bazy nie zapisze się nic. Ustawienie na potrzeby developmentu, może okazać się pomocne w sytuacji ,gdy metodą prób i błędów próbujemy naprawić jakiś błąd przy wystawianiu dokumentu, a nie chcemy żeby ten dokument się zapisał do bazy.
 * 	**database/@logCommunication** oraz **@logPath** – Przełącznik odpowiadający za logowanie komunikacji pomiędzy jądrem a bazą (i tylko tyle, to nie ma nic wspólnego z komunikacją pomiędzy oddziałami). Pierwszy atrybut może mieć wartości true lub false, a drugi to bezwzględna ścieżka do pliku, w którym ma zostać zapisana komunikacja. To ustawienie jest używane tylko na potrzeby testów jednostkowych i docelowo nawet nie powinno być tego node’a widocznego w xmlu (bo domyślnie jest wylaczone, jeżeli node database nie istnieje)

- **/configuration/connectionStrings** - tutaj jest miejsce, gdzie ustawiamy connection string do bazy, z którego będzie korzystało jądro.

- **/configuration/appSettings**
 * 	**LogFolder** – scieżka do katalogu, w którym będą logowane nieobsłużone wyjątki. W tym katalogu tworzone są pliki xml o nazwach z bieżącą datą w formacie rrrr-mm-dd.xml. Jeżeli wystąpi jakiś nieobsłużony błąd to jest tutaj logowane wiele cennych dla programistów informacji i byłoby dobrze jakby taki plik byłby załączany do wszystkich zgłoszeń z bugami (ale tylko plik z dnia, w którym wystąpił dany błąd)
 * 	**CacheFolder** – ścieżka do katalogu z cache’m dla repozytorium ilustracji
 * 	**RepositoryUrl** – adres do usługi z głównym repozytorium plików
 * 	**SkipCachingFromMainRepository** – dozwolone wartości to true i false. Jeżeli ustawimy na true to wszystkie ilustracje, które będą miały być ściągnięte z głównego repozytorium (wskazanego jako RepositoryUrl) nie będą cache’owane, bo zakłada się ze katalog z cache’m oraz z plikami repozytorium to te same katalogi.

Szablon pliku konfiguracji:
`
<configuration>
  <configSections>
    <section name="fractusKernel" type="Makolab.Fractus.Kernel.FractusKernelSectionHandler, Kernel"/>
    <section name="dependencyContainers" type="Makolab.Fractus.Commons.DependencyInjection.ContainerSectionHandler, Commons" />
  </configSections>
  
  <fractusKernel>
    <kernel mode="web" journal="simple" printServiceAddress="${KERNEL_SERVICE_URL}/PrintService.svc" />
    <session timeout="30" />
  </fractusKernel>

  <dependencyContainers>
    <container type="Makolab.Fractus.Kernel.DependencyInjection.KernelContainerProvider, Kernel" name="KernelContainer"/>
  </dependencyContainers>
  
  <connectionStrings>
    <add name="Main" connectionString="Server=${SQL_SERVER};database=${DB_NAME};${SQL_AUTHENTICATION};Application Name=FractusKernel" providerName="System.Data.SqlClient" />
  </connectionStrings>
  <appSettings>
    <add key="LogFolder" value="${LOG_FOLDER}" />
    <add key="TempFolder" value="${LOG_FOLDER}" />
    <add key="CacheFolder" value="${CACHE_FOLDER}" />
    <add key="RepositoryUrl" value="${REPOSITORY_URL}/Repository.svc" />
    <add key="SkipCachingForMainRepository" value="false" />
    <add key="RemoteOrderLogFolder" value="${LOG_FOLDER}"/>
  </appSettings>
  <system.web>
    <compilation debug="true" />
  </system.web>
  <!-- When deploying the service library project, the content of the config file must be added to the host's 
  app.config file. System.Configuration does not support config files for libraries. -->
  <system.serviceModel>
    <bindings>
      <basicHttpBinding>
        <binding name="SecureBinding" maxBufferSize="50000000" maxReceivedMessageSize="50000000">
          <readerQuotas maxDepth="32" maxStringContentLength="50000000" maxArrayLength="50000000" maxBytesPerRead="4096" maxNameTableCharCount="16384" />
          <security mode="Transport" />
        </binding>
        <binding name="UnsecureBinding" maxBufferSize="50000000" maxReceivedMessageSize="50000000">
          <readerQuotas maxDepth="32" maxStringContentLength="50000000" maxArrayLength="50000000" maxBytesPerRead="4096" maxNameTableCharCount="16384" />
        </binding>
      </basicHttpBinding>
      <webHttpBinding>
        <binding name="UnsecureRestBinding" maxBufferSize="50000000" maxReceivedMessageSize="50000000">
          <readerQuotas maxDepth="32" maxStringContentLength="50000000" maxArrayLength="50000000" maxBytesPerRead="4096" maxNameTableCharCount="16384" />
        </binding>
      </webHttpBinding>
    </bindings>
    <services>
      <service behaviorConfiguration="Makolab.Fractus.Kernel.Services.KernelServiceBehavior"
        name="Makolab.Fractus.Kernel.Services.KernelService">
        <endpoint address="" binding="basicHttpBinding" bindingConfiguration="UnsecureBinding"
          contract="Makolab.Fractus.Kernel.Services.IKernelService" />
        <endpoint address="mex" binding="mexHttpBinding" contract="IMetadataExchange" />
        <host>
          <baseAddresses>
            <add baseAddress="${KERNEL_SERVICE_URL}/KernelService/" />
          </baseAddresses>
        </host>
      </service>
      
      <service behaviorConfiguration="Makolab.Fractus.Kernel.Services.KernelServiceBehavior"
        name="Makolab.Fractus.Kernel.Services.PrintService">
        <endpoint address="" behaviorConfiguration="WebBehavior" binding="webHttpBinding"
          bindingConfiguration="UnsecureRestBinding" contract="Makolab.Fractus.Kernel.Services.IPrintService" />
        <host>
          <baseAddresses>
            <add baseAddress="${KERNEL_SERVICE_URL}/PrintService/" />
          </baseAddresses>
        </host>
      </service>

      <service behaviorConfiguration="Makolab.Fractus.Kernel.Services.KernelServiceBehavior"
        name="Makolab.Fractus.Kernel.Services.RepositoryService">
        <endpoint address="" behaviorConfiguration="WebBehavior" binding="webHttpBinding"
          bindingConfiguration="UnsecureRestBinding" contract="Makolab.Fractus.Kernel.Services.IRepositoryService" />
        <host>
          <baseAddresses>
            <add baseAddress="${KERNEL_SERVICE_URL}/RepositoryService/" />
          </baseAddresses>
        </host>
      </service>
    </services>
    <behaviors>
      <endpointBehaviors>
        <behavior name="WebBehavior">
          <webHttp />
        </behavior>
      </endpointBehaviors>
      <serviceBehaviors>
        <behavior name="Makolab.Fractus.Kernel.Services.KernelServiceBehavior">
          <!-- To avoid disclosing metadata information, 
          set the value below to false and remove the metadata endpoint above before deployment -->
          <serviceMetadata httpGetEnabled="True" />
          <!-- To receive exception details in faults for debugging purposes, 
          set the value below to true.  Set to false before deployment 
          to avoid disclosing exception information -->
          <serviceDebug includeExceptionDetailInFaults="true" />
        </behavior>
      </serviceBehaviors>
    </behaviors>
  </system.serviceModel>
</configuration>`
