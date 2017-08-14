## Carga de relaciones EF

Define la forma en que se carga las relaciones de una consulta en EF. Para mayor informacion revice el siguiente link https://msdn.microsoft.com/en-us/library/jj574232(v=vs.113).aspx

### Desabilitar lazy loading

Muchas veses se tiene que cuando se carga las relaciones, en los servicios rest tenemos problemas de **referencia circular**. El siguiente codigo desabilita la carga dinamica de entidades relacionadas.

**Archivo Que almacena el context:** Cuando se inporta un modelo con EF se autogenera una clase que contiene el context de un proyecto. En esta clase hay que buscar la carga dinammica de entidades y desabilitarla.

	public class BloggingContext : DbContext 
	{ 
		public BloggingContext() 
		{ 
			this.Configuration.LazyLoadingEnabled = false; 
		} 
	}

### Carga explicita de Entidades Relacionadas (Explicitly Loading)

Una vez que se desactiva la carga dinamica de relaciones. El siguiente codigo muestra como cargar las relaciones de un objeto.

	using (var context = new BloggingContext()) 
	{ 
		var post = context.Posts.Find(2); 
	 
		// Load the blog related to a given post 
		context.Entry(post).Reference(p => p.Blog).Load(); 
	 
		// Load the blog related to a given post using a string  
		context.Entry(post).Reference("Blog").Load(); 
	 
		var blog = context.Blogs.Find(1); 
	 
		// Load the posts related to a given blog 
		context.Entry(blog).Collection(p => p.Posts).Load(); 
	 
		// Load the posts related to a given blog  
		// using a string to specify the relationship 
		context.Entry(blog).Collection("Posts").Load(); 
	}

## Transacciones en Segundo Plano
Este tipo de transacciones se enjecutan en segundo plano. La finalidad de esto, es prevenir que se bloquee la base de datos ante grandes operaciones.

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        using (var ctx = new SIGSConexion())
        {
        }
    }
## Join

    var auxJoin = ctx.Persona.Join(ctx.Empresa, pe => pe.IdEmpresa, em => em.IdEmpresa, (pe, em) => new{
        em , pe
    }).Select(x=> new {
        x.em.Nombre,
        x.pe.Identificacion
    }).FirstOrDefault();

## Bibliografia

**Consultas con Include:** https://docs.microsoft.com/en-us/ef/core/querying/related-data

**Desabilitar la Carga de Relaciones EF:** https://msdn.microsoft.com/en-us/library/jj574232(v=vs.113).aspx

**EntityFramework Separar capa Entidades:** http://nullablecode.com/2013/09/splitting-entity-framework-model-classes-separate-projects/