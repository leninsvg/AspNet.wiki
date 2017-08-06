
### Transacciones en Segundo Plano
Este tipo de transacciones se enjecutan en segundo plano. La finalidad de esto, es prevenir que se bloquee la base de datos ante grandes operaciones.

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        using (var ctx = new SIGSConexion())
        {
        }
    }
### Join

    var auxJoin = ctx.Persona.Join(ctx.Empresa, pe => pe.IdEmpresa, em => em.IdEmpresa, (pe, em) => new{
        em , pe
    }).Select(x=> new {
        x.em.Nombre,
        x.pe.Identificacion
    }).FirstOrDefault();

### Bibliografia

**Consultas con Include:** https://docs.microsoft.com/en-us/ef/core/querying/related-data

**Desabilitar la Carga de Relaciones EF:** https://msdn.microsoft.com/en-us/library/jj574232(v=vs.113).aspx

**EntityFramework Separar capa Entidades:** http://nullablecode.com/2013/09/splitting-entity-framework-model-classes-separate-projects/