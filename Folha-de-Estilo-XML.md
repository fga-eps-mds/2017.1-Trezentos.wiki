#### 1. Atribuição de ID's

**1.1** Deve-se usar o padrão snake_case para atribuir um ID.

```XML

<!--exemplo bom-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"/>

<!--exemplo ruim-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/loginButton"/>

```

**1.2** Deve-se colocar o tipo de tag ao final do ID

```XML
<!--exemplo bom-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"/>

<!--exemplo ruim-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login"/>

```

#### 2. Strings

**2.1** Toda string deve ser invocada como variável do arquivo de strings
```XML
<!--exemplo bom-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"
    android:text="@string/login"/>

<!--exemplo ruim-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"
    android:text="Login"/>
```

#### 3. Tags

**3.1** Caso não haja nada entre duas tags, não deve haver uma tag de fechamento
```XML
<!--exemplo bom-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"
    android:text="@string/login"/>

<!--exemplo ruim-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"
    android:text="@string/login"/></Button>
```