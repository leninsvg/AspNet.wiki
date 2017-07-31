
### Transacciones vomo demonios

    using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
            {
                using (var ctx = new SIGSConexion())
                {
                    
                }
            }
