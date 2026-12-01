# Autenticación de usuarios

## Clase Empleado

```csharp
public class Empleado
{
    public int Id {  get; set; }
    public string? Codigo {  get; set; }
    public string? Nombre {  get; set; }
    public string? Apellido { get; set;  }
    public string? Telefono { get; set;  }
    public string? Correo { get; set;  }
    public Empleado() { }
    public Empleado(int id)
    {
        Id = id;
    }
    public Empleado(int id, string codigo, string nombre, string apellido, string telefono, string correo)
    {
        this.Id = id;
        this.Codigo = codigo;
        this.Nombre = nombre;
        this.Apellido = apellido;
        this.Telefono = telefono;
        this.Correo = correo;
    }
}
```

## Clase EmpleadoDAL

```csharp
public class EmpleadoDAL : ICatalogo<Empleado>
{
    public static bool Actualizar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static int Agregar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static Empleado Buscar(Empleado param1)
    {
        Empleado empleado = null;
        try
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {

                SqlCommand cmd = new SqlCommand("select Id,isnull(Codigo,''),Nombre, Apellido,isnull(Telefono,''),isnull(Correo,'') from Empleados Where Id = @Id", conn);
                cmd.Parameters.AddWithValue("@Id", param1.Id);
                SqlDataReader lector = cmd.ExecuteReader();
                if (lector.HasRows)
                {
                    if (lector.Read())
                    {
                        empleado = new Empleado(lector.GetInt32(0), lector.GetString(1), lector.GetString(2), lector.GetString(3), lector.GetString(4), lector.GetString(5));

                    }
                    lector.Close();
                }
                conn.Close();
            }
        }
        catch (Exception ex)
        {
            new Log(ex.Message);
        }
        return empleado;
    }

    public static bool Eliminar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static List<Empleado> ObtenerTodos()
    {
        throw new NotImplementedException();
    }
}
```

## Clase EmpleadoBLL

```csharp
public class EmpleadoBLL : ICatalogo<Empleado>
{
    public static bool Actualizar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static int Agregar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static Empleado Buscar(Empleado param1)
    {
        return EmpleadoDAL.Buscar(param1);
    }

    public static bool Eliminar(Empleado param1)
    {
        throw new NotImplementedException();
    }

    public static List<Empleado> ObtenerTodos()
    {
        throw new NotImplementedException();
    }
}
```

## Clase Credendial en la capa InventarioAC.EL

```csharp
public class Credencial
{
    public string? Usuario {  get; set; }
    public string? Contrasena { get; set;  }
    public Empleado? Empleado { get; set; }
    public bool? Valida { get; set; }
}
```

## Clase AutenticacionDAL

```csharp
public class AutenticacionDAL
{
    public static Credencial Autenticar(Credencial credencial)
    {
        try
        {
            using (SqlConnection conn = ConexionBD.Conectar())
            {
                SqlCommand cmd = new SqlCommand(@"SELECT Id FROM Usuarios WHERE Usuario = @Usuario AND Contrasena = HASHBYTES('SHA2_256', @Contrasena)", conn);
                //cmd.Parameters.AddWithValue("@Usuario", credencial.Usuario);
                //cmd.Parameters.AddWithValue("@Contrasena", credencial.Contrasena );
                cmd.Parameters.Add("@Usuario", SqlDbType.VarChar, 50).Value = credencial.Usuario;
                cmd.Parameters.Add("@Contrasena", SqlDbType.VarChar, 100).Value = credencial.Contrasena;
                SqlDataReader lector = cmd.ExecuteReader();
                if (lector.HasRows)
                {
                    if (lector.Read())
                    {
                        credencial.Valida = true;
                        credencial.Empleado = EmpleadoDAL.Buscar(new Empleado(lector.GetInt32(0)));
                    }
                }
                conn.Close();
            }
        }
        catch (Exception ex)
        {
            new Log(ex.Message);
        }
        return credencial;
    }
}
```

## Clase AutenticacionBLL

```csharp
public class AutenticacionBLL
{
    public static Credencial Autenticar(Credencial credencial)
    {
        return AutenticacionDAL.Autenticar(credencial);
    }
}
```

## Configure MDIParent1

**using**

```csharp
using InventarioAC.EL;
using InventarioAC.BLL;
```

**Modifique el constructor de MDIParent1** 

```csharp
Credencial credencial = null;

public MDIParent1(Credencial credencial)
{
    InitializeComponent();
    this.credencial = credencial;
}
```

**Modifique el evento Load**

```csharp
private void MDIParent1_Load(object sender, EventArgs e)
{
    this.toolStripStatusLabel1.Text = "Usuario: " + this.credencial.Empleado.Nombre + " " + this.credencial.Empleado.Apellido;
}
```

## Diseño del formulario FormAutenticacion 

![alt text](./img/FormAutenticacion.png)  


<table>
<tr>
<th>Nombre</th>
<th>Descripción</th>
<tr>
<td>txtUsuario</td>
<td>Cuadro de texto para ingresar el nombre del usuario</td>
</tr>
<tr>
<td>txtContrasena</td>
<td>Cuadro de texto para ingresar la contraseña</td>
</tr>
</tr>
<tr>
<td>btnIniciarSesion</td>
<td>Botón para iniciar sesión en la aplicación</td>
</tr>
<tr>
<td>chkMostrarContrasena</td>
<td>Casilla de verificación para mostrar u ocultar la contraseña</td>
</tr>
<tr>
<td>btnCerrar</td>
<td>Botón para cerrar la aplicación</td>
</tr>
</table>

**Agregue la capa BLL y la capa EL en FormAutenticacion**

```csharp
using InventarioAC.BLL;
using InventarioAC.EL;
```

**Evento Click del botón btnIniciarSesion**

```csharp
private void btnIniciarSesion_Click(object sender, EventArgs e)
{
    if (String.IsNullOrEmpty(txtUsuario.Text) || String.IsNullOrEmpty(txtContrasena.Text))
    {
        MessageBox.Show("Ingrese usuario y contraseña", "Autenticación", MessageBoxButtons.OK, MessageBoxIcon.Warning);
    }
    else
    {
        Credencial cred = new Credencial();
        cred.Usuario = txtUsuario.Text.Trim();
        cred.Contrasena = txtContrasena.Text.Trim();
        Credencial credencial = AutenticacionBLL.Autenticar(cred);
        if (credencial != null && credencial.Valida == true)
        {
            MDIParent1 mdi = new MDIParent1(credencial);
            this.Hide();
            mdi.Show();
        }
        else
        {
            MessageBox.Show("Credenciales incorrectas", "Acceso denegado", MessageBoxButtons.OK, MessageBoxIcon.Warning);
        }
    }
}
```

**Programe el evento CheckedChanged de la casilla de verificación chkMostrarContrasena**

```csharp
private void chkMostrarContrasena_CheckedChanged(object sender, EventArgs e)
{
    if (chkMostrarContrasena.Checked)
    {
        txtContrasena.PasswordChar = '\0';
    }
    else
    {
        txtContrasena.PasswordChar = '*';
    }
}
```

**Programe el evento Click del botón btnCerrar**

```csharp
private void btnCerrar_Click(object sender, EventArgs e)
{
    Application.Exit();
}
```

## Configure el formulario FormAutenticacion en el método Main de la clase Program

```csharp
static void Main()
{
    // To customize application configuration such as set high DPI settings or default font,
    // see https://aka.ms/applicationconfiguration.
    ApplicationConfiguration.Initialize();
    Application.Run(new FormAutenticacion());
}
```