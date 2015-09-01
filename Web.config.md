# Web.config
## DataBase 数据库选择
    <appSettings>      
      <add key="DataBase" value="Jet" /> <!--Access 2003-->
      <add key="DataBase" value="Ace"/> <!--Access 2007-->
      <add key="DataBase" value="SQL"/> <!--MSSQL2015 and latter-->
      <add key="DataBase" value="SqlEarly" /> <!--before MSSQL2015-->
      <add key="DataBase" value="MySql" /> <!--MySql-->
    </appSettings>
## ConnectionString 连接字符串
    <connectionStrings>
      <add name="Easy" connectionString="App_Data/Database.mdb" />
    </connectionStrings>
# Views > Web.config
## 使用 Easy.Web.Page.ViewPage
    <pages pageBaseType="Easy.Web.Page.ViewPage">
      <namespaces>
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Routing" />
        <add namespace="Easy.Extend" />
        <add namespace="Easy.Web.Extend"/>
      </namespaces>
    </pages>
