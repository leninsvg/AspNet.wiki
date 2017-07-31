
### Transacciones vomo demonios

     using (new TransactionScope(TransactionScopeOption.RequiresNew, new TransactionOptions() { IsolationLevel = IsolationLevel.ReadUncommitted }))
            {
                using (var ctx = new SIGSConexion())
                {
                    if (!existeDependencia)
                        existeDependencia = ctx.PrecioDetalleVariable.Where(pv => pv.IdPrecioVariable == idPrecioVariable).Count() > 0;
                }
            }
