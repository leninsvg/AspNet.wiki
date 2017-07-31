
### Transacciones como demonios

Este tipo de transacciones se enjecutan en segundo plano en la base de datos. La finalidad de esto es prevenir que la base de datos se bloque ante grandes operaciones.

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
    {
        using (var ctx = new SIGSConexion())
        {
        }
    }
