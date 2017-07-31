
### Transacciones en Segundo Plano
Este tipo de transacciones se enjecutan en segundo plano. La finalidad de esto, es prevenir que se bloquee la base de datos ante grandes operaciones.

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        using (var ctx = new SIGSConexion())
        {
        }
    }

### Bibliografia

**Consultas con Include:** https://docs.microsoft.com/en-us/ef/core/querying/related-data

**Desabilitar la Carga de Relaciones EF:** https://msdn.microsoft.com/en-us/library/jj574232(v=vs.113).aspx