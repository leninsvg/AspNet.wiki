### Validaciones Cortas (If & Else cortos)

Son validaciones que funcionan como un if y else pequeños, para el siguiente ejemplo se tiene la exprecion **person == null**, aqui pregunta si person es null retorna **true** caso contrario retorna **false**.

    var person = GetPerson(1);
    string res = person == null ? true : false;

### Envio Email

	public Email SendMailHtml(Email email)
	{          
		try
		{
			System.Net.Mail.MailMessage auxEmail = new System.Net.Mail.MailMessage();
			auxEmail.From = new System.Net.Mail.MailAddress(Convert.ToString(ConfigurationManager.AppSettings["Mail"]));
			auxEmail.To.Add(email.Sender); //Remitente
			auxEmail.CC.Add(email.Transmitter); //Transmisor
			auxEmail.Subject = email.Subject; //Asunto
			auxEmail.Body = email.Body; //Cuerpo HTML               
			auxEmail.IsBodyHtml = true;
			auxEmail.Priority = System.Net.Mail.MailPriority.High;
			
			//Adjunta el Archivo a una Path especifico para luego ser enviado
			System.Net.Mail.SmtpClient smtp1 = new System.Net.Mail.SmtpClient();
			smtp1.Host = Convert.ToString(ConfigurationManager.AppSettings["ServerSMTP"]); //Servidor SMTP
			smtp1.Port = Convert.ToInt32(ConfigurationManager.AppSettings["Port"]); //Puerto

			smtp1.Credentials = new System.Net.NetworkCredential(Convert.ToString(ConfigurationManager.AppSettings["codigo"]), Convert.ToString(ConfigurationManager.AppSettings["clave"]));
			smtp1.Send(auxEmail); // Envio mail
			email.Sent = true; //Estado
		}
		catch (Exception ex)
		{
			log.WriteLog("Error en SendMailHtml: " + ex.Message, "Error de Proceso", "Error");
			email.Sent = false;
		}
		return email;          
	}

### Auditoria

Estructuta de tabla auditora. Para mayor documentación dirigirse al link de la parte inferior.

	ID    int    
	KeyFieldID    int    
	AuditActionTypeENUM    int   
	DateTimeStamp    datetime    
	DataModel    nvarchar(100)   
	Changes    nvarchar(MAX)    
	ValueBefore    nvarchar(MAX)   
	ValueAfter    nvarchar(MAX)   

### Mapeo de Entidades

Nuget PackageManager **AutoMapper**

    using (var db = new Data.StoreDataBase.ModelStoreContainer())
    {
        List<Product> listProduct = null;
        listProduct = Mapper.Map<ICollection<Data.StoreDataBase.Product>, List<Product>>(db.Product.ToList());
    }


### Bibliografía

**Audit Trial:** https://www.codeproject.com/Articles/1019511/Audit-trail-and-data-versioning-with-Csharp-and-MV

**Mapper Documentacion:** https://github.com/AutoMapper/AutoMapper/wiki/Lists-and-arrays