# Token

Proyecto que contiene el token **AspNet.WebApi**

### Importaciones(Nuget Package Manager)

1. Microsoft.Owin.Host.SystemWeb
1. Microsoft.Owin.Security.OAuth
1. Microsoft.Owin.Cors

### Implementacion MyAuthorizationServerProvider.cs

Esta clase realiza la validacion del los usuario y genera un token

    using Microsoft.Owin.Security.OAuth;
    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Security.Claims;
    using System.Threading.Tasks;
    using System.Web;

    namespace AspNet.WebApi
    {
        public class MyAuthorizationServerProvider : OAuthAuthorizationServerProvider
        {
            public override async Task ValidateClientAuthentication(OAuthValidateClientAuthenticationContext context)
            {
                context.Validated();//Valida el cliente
            }

            /// <summary>
            /// Valida la credencial y genera el token
            /// </summary>
            /// <param name="context"></param>
            /// <returns></returns>
            public override async Task GrantResourceOwnerCredentials(OAuthGrantResourceOwnerCredentialsContext context)
            {
                var identity = new ClaimsIdentity(context.Options.AuthenticationType);
                if (context.UserName == "admin" && context.Password == "admin")
                {
                    identity.AddClaim(new Claim(ClaimTypes.Role, "admin"));
                    identity.AddClaim(new Claim("username", "admin"));
                    identity.AddClaim(new Claim(ClaimTypes.Name, "Sourv Mondal"));
                }
                else if (context.UserName == "user" && context.Password == "user")
                {
                    identity.AddClaim(new Claim(ClaimTypes.Role, "user"));
                    identity.AddClaim(new Claim("username", "user"));
                    identity.AddClaim(new Claim(ClaimTypes.Name, "Suresh Sha"));
                    context.Validated(identity);
                }
                else
                {
                    context.SetError("invalid_grant", "Provider username and password is incorrect");
                }
            }
        }
    }

### Implementacion Startup.cs

    using System;
    using System.Threading.Tasks;
    using Microsoft.Owin;
    using Owin;
    using Microsoft.Owin.Security.OAuth;
    using System.Web.Http;

    [assembly: OwinStartup(typeof(AspNet.WebApi.Startup))]

    namespace AspNet.WebApi
    {
        public class Startup
        {
            public void Configuration(IAppBuilder app)
            {
                //Habilitacion cors origin request
                app.UseCors(Microsoft.Owin.Cors.CorsOptions.AllowAll);
                var myProvider = new MyAuthorizationServerProvider();
                OAuthAuthorizationServerOptions options = new OAuthAuthorizationServerOptions()
                {
                    AllowInsecureHttp = true,
                    TokenEndpointPath = new PathString("/token"),//Path del token
                    AccessTokenExpireTimeSpan = TimeSpan.FromDays(1),//Duracion del Token
                    Provider = myProvider
                };
                app.UseOAuthAuthorizationServer(options);
                app.UseOAuthBearerAuthentication(new OAuthBearerAuthenticationOptions());
                HttpConfiguration config = new HttpConfiguration();
                WebApiConfig.Register(config);
            }
        }
    }

### Implementacion Clase AuthorizeAttribute

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Web;
    using System.Web.Http.Controllers;

    namespace AspNet.WebApi
    {
        public class AuthorizeAttribute : System.Web.Http.AuthorizeAttribute
        {
            protected override void HandleUnauthorizedRequest(HttpActionContext actionContext)
            {
                if (!HttpContext.Current.User.Identity.IsAuthenticated)
                {
                    base.HandleUnauthorizedRequest(actionContext);
                }
                else
                {
                    actionContext.Response = new System.Net.Http.HttpResponseMessage(System.Net.HttpStatusCode.Forbidden);
                }
            }
        }
    }

### Controller (Ejemplo con Token)


    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Net;
    using System.Net.Http;
    using System.Security.Claims;
    using System.Web.Http;

    namespace AspNet.WebApi.Controllers
    {
        public class DataController : ApiController
        {
            /// <summary>
            /// Acceso sin token
            /// </summary>
            /// <returns></returns>
            [AllowAnonymous]
            [HttpGet]
            [Route("Api/Data/ForAll")]
            public IHttpActionResult Get()
            {
                return Ok("Now server time is: " + DateTime.Now.ToString());
            }
            /// <summary>
            /// Acceso con token
            /// </summary>
            /// <returns></returns>
            [Authorize]
            [HttpGet]
            [Route("Api/Data/Authenticate")]
            public IHttpActionResult GetForAuthenticate()
            {
                var identy = (ClaimsIdentity)User.Identity;
                return Ok("Hello" + identy.Name);
            }
            /// <summary>
            /// Acceso con Token
            /// </summary>
            /// <returns></returns>
            [Authorize(Roles = "admin")]
            [HttpGet]
            [Route("Api/Data/Authorize")]
            public IHttpActionResult GetForAdmin()
            {
                var identity = (ClaimsIdentity)User.Identity;
                var roles = identity.Claims
                    .Where(c => c.Type == ClaimTypes.Role)
                    .Select(c => c.Value);
                return Ok("Hello " + identity.Name + " Role " + string.Join(",", roles.ToList()));
            }
        }
    }

### Obtencion del Token

	http://localhost:xxxx/token
	Content-Type →application/json;charset=UTF-8
	
	{
		username: 'user',
		password: 'user',
		grant_type: 'password'
	}

### Bibliografía

https://www.youtube.com/watch?v=rMA69bVv0U8