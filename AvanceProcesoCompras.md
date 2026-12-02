# Compra de producto

:warning: El proceso no está terminado. Tiene la parte lógica de las capas DAL y BLL; pero la interfaz gráfica donde se capturan los datos solo se ha simulado mediante un botón donde se llena una compra con datos estáticos (como se explicó el 2/12/2006).  

:books: El formulario se diseña en la capa `InventarioAC.UI` 

![alt text](./img/FormCompras.png)  

Nombre del botón `btnRegistrarCompra` 

:mega: La programación del botón `btnRegistrarCompra` se muestra casi al final de esta guía para evitar que genere errores (necesita crear varias clases antes - estas clases se muestran a continuación).  

## Clases de la capa `InvenarioAC.EL` 

**Clase `Cliente`**  

```csharp
public class Cliente
{
    public int Id { get; set;  }
    public string Nombre { get; set; }
}
```

**Clase `Proveedor`**  

```csharp
public class Proveedor
{
    public int Id { get; set; }
    public string? Codigo { get; set; }
    public string? Nombre { get; set; }
    public Proveedor() { }
    public Proveedor(int id)
    {
        Id = id;
    }
    public Proveedor(int id, string codigo, string nombre)
    {
        Id = id;
        Codigo = codigo;
        Nombre = nombre;
    }
}
```

**Clase `DetalleCompra`**  

```csharp
public class DetalleCompra
{
    public int Id { get; set; }
    public Int16 Cantidad { get; set; }
    public decimal PrecioUnitario { get; set; }
    public decimal Monto { get; set; }
    public string? Descripcion { get; set; }
    public int CompraId { get; set; }
    public int InventarioId { get; set; }
}
```  

**Clase `Compra`**  

```csharp
public class Compra
{
    public int Id { get; set; }
    public string? NumeroComprobante { get; set; }
    public DateTime Fecha { get; set; }
    public decimal SubTotal { get; set; }
    public decimal Iva { get; set; }
    public decimal Total { get; set; }
    public Proveedor? Proveedor { get; set; }
    public int UsuarioId { get; set; }
    public List<DetalleCompra>? DetalleCompra { get; set; }
    public override string ToString()
    {
        return "Fecha: " + this.Fecha.ToShortDateString() + ", comprobante: " + this.NumeroComprobante.Trim() + ", total: " + this.Total.ToString("C2");
    }
}
```

## Clases de la capa `InventarioAC.DAL` 

**Clase `ClienteDAL` 

:warning: Está pendiente; pero no es necesaria por el momento.

```csharp
public class ClienteDAL
{
    // Agregar, Buscar, Actualizar, Eliminar, etc.
}
```


**Clase `ProveedorDAL`**  

```csharp
public class ProveedorDAL : ICatalogo<Proveedor>
{
    public static bool Actualizar(Proveedor param1)
    {
        throw new NotImplementedException();
    }

    public static int Agregar(Proveedor param1)
    {
        throw new NotImplementedException();
    }

    public static Proveedor Buscar(Proveedor param1)
    {
        Proveedor? prov = null;
        try
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {
                string sql = String.Format("SELECT Id, Codigo, Nombre FROM Proveedores WHERE Id={0}", param1.Id);
                SqlCommand comando = new SqlCommand(sql, conn);
                SqlDataReader lector = comando.ExecuteReader();
                if (lector.HasRows)
                {
                    if (lector.Read())
                    {
                        string codigo = lector.GetString(1);
                        string nombre = lector.GetString(2);
                        prov = new Proveedor(param1.Id, codigo, nombre);
                    }
                }
                conn.Close();
            }
        }
        catch (Exception ex)
        {
            new Log(ex.Message);
        }
        return prov;
    }

    public static bool Eliminar(Proveedor param1)
    {
        throw new NotImplementedException();
    }

    public static List<Proveedor> ObtenerTodos()
    {
        throw new NotImplementedException();
    }
}
```

**Clase `CompraDAL`**  

```csharp
public class CompraDAL
{
    #region Lógica para agregar una compra
    public int Agregar(Compra compra)
    {
        int CompraId = -1;
        if (compra != null && compra.DetalleCompra != null && compra.Proveedor != null)
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {
                SqlTransaction transaccion = conn.BeginTransaction();
                try
                {
                    // GUARDANDO LA INFORMACIÓN DEL ENCABEZADO DE COMPRA
                    SqlCommand cmdCompra = new SqlCommand("insert into Compras(NumeroComprobante, Fecha, SubTotal, Iva, Total, ProveedorId, UsuarioId) OUTPUT INSERTED.Id values(@NumeroComprobante, @Fecha, @SubTotal, @Iva, @Total, @ProveedorId, @UsuarioId)", conn);
                    cmdCompra.Parameters.AddWithValue("@NumeroComprobante", compra.NumeroComprobante);
                    cmdCompra.Parameters.AddWithValue("@Fecha", compra.Fecha);
                    cmdCompra.Parameters.AddWithValue("@SubTotal", compra.SubTotal);
                    cmdCompra.Parameters.AddWithValue("@Iva", compra.Iva);
                    cmdCompra.Parameters.AddWithValue("@Total", compra.Total);
                    cmdCompra.Parameters.AddWithValue("@ProveedorId", compra.Proveedor.Id);
                    cmdCompra.Parameters.AddWithValue("@UsuarioId", compra.UsuarioId);
                    cmdCompra.Transaction = transaccion;
                    object resultado = cmdCompra.ExecuteScalar();
                    if (resultado != null && resultado != DBNull.Value)
                    {
                        CompraId = Convert.ToInt32(resultado);
                    }
                    // GUARDANDO INFORMACIÓN DEL DETALLE DE COMPRA
                    foreach (DetalleCompra detalleCompra in compra.DetalleCompra)
                    {
                        // Insertando la información de cada producto comprado
                        SqlCommand cmdDetalle = new SqlCommand("insert into DetalleCompras(Cantidad, PrecioUnitario, Monto, CompraId, InventarioId) values(@Cantidad, @PrecioUnitario, @Monto, @CompraId, @InventarioId)", conn);
                        cmdDetalle.Parameters.AddWithValue("@Cantidad", detalleCompra.Cantidad);
                        cmdDetalle.Parameters.AddWithValue("@PrecioUnitario", detalleCompra.PrecioUnitario);
                        cmdDetalle.Parameters.AddWithValue("@Monto", detalleCompra.Monto);
                        cmdDetalle.Parameters.AddWithValue("@CompraId", CompraId);
                        cmdDetalle.Parameters.AddWithValue("@InventarioId", detalleCompra.InventarioId);
                        cmdDetalle.Transaction = transaccion;
                        resultado = cmdDetalle.ExecuteScalar();
                        if (resultado != null && resultado != DBNull.Value)
                        {
                            detalleCompra.Id = Convert.ToInt32(resultado);
                        }

                        // Actualizando la existencia de cada producto comprado.
                        SqlCommand cmdIncrementarInventario = new SqlCommand("update Inventarios set Stock = Stock + @Cantidad where Id = @InventarioId", conn);
                        cmdIncrementarInventario.Parameters.AddWithValue("@InventarioId", detalleCompra.InventarioId);
                        cmdIncrementarInventario.Parameters.AddWithValue("@Cantidad", detalleCompra.Cantidad);
                        cmdIncrementarInventario.Transaction = transaccion;
                        cmdIncrementarInventario.ExecuteScalar();
                    }
                    transaccion.Commit();
                }
                catch (Exception ex)
                {
                    new Log(ex.Message);
                    transaccion.Rollback();
                }
                finally
                {
                    conn.Close();
                }
            }

        }
        else
        {
            new Log("La compra, detalle de compra, proveedor o usuario es NULL");
        }
        return CompraId;
    }
    #endregion

    #region Obtener datos de todas las compras
    public List<Compra> Todos()
    {
        List<Compra>? lista = null;
        try
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {
                string sql = "select Id,NumeroComprobante,Fecha,SubTotal,Iva,Total,ProveedorId,UsuarioId from Compras";
                SqlCommand comando = new SqlCommand(sql, conn);
                SqlDataReader lector = comando.ExecuteReader();
                if (lector.HasRows)
                {
                    lista = new List<Compra>();
                    while (lector.Read())
                    {
                        Compra cp = new Compra
                        {
                            Id = lector.GetInt32(0),
                            NumeroComprobante = lector.GetString(1),
                            Fecha = lector.GetDateTime(2),
                            SubTotal = lector.GetDecimal(3),
                            Iva = lector.GetDecimal(4),
                            Total = lector.GetDecimal(5),
                            Proveedor = ProveedorDAL.Buscar(new Proveedor { Id = lector.GetInt32(6) }),
                            UsuarioId = lector.GetInt32(7)
                        };
                        lista.Add(cp);
                    }
                }
                conn.Close();
            }
        }
        catch (Exception ex)
        {
            new Log(ex.Message);
        }
        return lista;
    }
    #endregion

    #region Obtener los detalles de una compra
    public List<DetalleCompra>? ObtenerDetalleCompra(int id)
    {
        List<DetalleCompra> lista = null;
        try
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {
                string sql = String.Format("select a.Id, a.Cantidad,a.PrecioUnitario,a.Monto,b.Descripcion from DetalleCompras a inner join Inventarios b on a.InventarioId = b.Id where a.CompraId = {0}", id);
                SqlCommand comando = new SqlCommand(sql, conn);
                SqlDataReader lector = comando.ExecuteReader();
                if (lector.HasRows)
                {
                    lista = new List<DetalleCompra>();
                    while (lector.Read())
                    {
                        DetalleCompra dc = new DetalleCompra
                        {
                            Id = lector.GetInt32(0),
                            Cantidad = lector.GetInt16(1),
                            PrecioUnitario = lector.GetDecimal(2),
                            Monto = lector.GetDecimal(3),
                            Descripcion = lector.GetString(4),
                        };
                        lista.Add(dc);
                    }
                }
                conn.Close();
            }
        }
        catch (Exception ex)
        {
            new Log(ex.Message);
        }
        return lista;
    }
    #endregion
}
```

##Clases de la capa `InventarioAC.BLL`  

**Clase `ClienteBLL`**

:warning: El código está pendiente; pero no es necesario por el momento.  

```csharp
public class ClienteBLL
{
}
```

**Clase `ProveedorBLL`**

```csharp
public class ProveedorBLL
{
    public int Agregar(Compra compra)
    {
        return new CompraDAL().Agregar(compra);
    }
    public List<Compra> Todos()
    {
        return new CompraDAL().Todos();
    }
    public List<DetalleCompra>? ObtenerDetalleCompra(int id)
    {
        return new CompraDAL().ObtenerDetalleCompra(id);
    }
}
```

**Clase `CompraBLL`**  

```csharp
public class CompraBLL
{
    public int Agregar(Compra compra)
    {
        return new CompraDAL().Agregar(compra);
    }
    public List<Compra> Todos()
    {
        return new CompraDAL().Todos();
    }
    public List<DetalleCompra>? ObtenerDetalleCompra(int id)
    {
        return new CompraDAL().ObtenerDetalleCompra(id);
    }
}
```

## Formulario de compras

Este es el formulario que diseñó al inicio. Ahora va a programar el único botón que tiene para probar el proceso de compras.   

![alt text](./img/FormCompras.png)  

**Programación del evento `Click` del botón `btnRegistrarCompra`** 

```csharp
private void btnRegistrarCompra_Click(object sender, EventArgs e)
{
    Compra comp = new Compra();
    //comp.Id = 1;
    comp.NumeroComprobante = "10102020";
    comp.Fecha = DateTime.Now;
    comp.SubTotal = 350.81M;
    comp.Iva = 45.6053M;
    comp.Total = 396.4153M;
    comp.Proveedor = new Proveedor { Id = 1 };
    comp.UsuarioId = 1;

    List<DetalleCompra> filas = new List<DetalleCompra>();

    DetalleCompra fila1 = new DetalleCompra();
    //fila1.Id = 1;
    fila1.Cantidad = 2;
    fila1.PrecioUnitario = 9.78M;
    fila1.Monto = 19.56M;
    fila1.InventarioId = 1;

    DetalleCompra fila2 = new DetalleCompra();
    fila2.Cantidad = 5;
    fila2.PrecioUnitario = 66.25M;
    fila2.Monto = 331.25M;
    fila2.InventarioId = 3;

    filas.Add(fila1);
    filas.Add(fila2);

    comp.DetalleCompra = filas;

    int id = new CompraBLL().Agregar(comp);

    if (id > 0)
        MessageBox.Show("La compra fue registrada", "Agregar compra", MessageBoxButtons.OK, MessageBoxIcon.Information);
    else
        MessageBox.Show("La compra no fue registrada", "Agregar compra", MessageBoxButtons.OK, MessageBoxIcon.Warning);
}
```

## Agregar una opción en el formulario MDIParent1

Se agregará una opción para acceder al formulario de compras desde el menú del formulario MDIParent1.  

![alt text](./img/MenuProcesos.png)  

En la opción `Compras` del menú agregue la siguiente programación para ingresar al formulario de compras (:exclamation: no olvide que el proceso de compras solo es un avance -  NO ESTÁ FINALIZADO) 

```csharp
FormCompras form = new FormCompras();
form.MdiParent = this;
form.Show();
``` 

