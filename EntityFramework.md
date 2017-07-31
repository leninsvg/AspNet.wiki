
### Transacciones en Segundo Plano
Este tipo de transacciones se enjecutan en segundo plano. La finalidad de esto, es prevenir que se bloquee la base de datos ante grandes operaciones.

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        using (var ctx = new SIGSConexion())
        {
        }
    }
