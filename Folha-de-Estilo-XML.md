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

#### 4. Tamanho da linha

**4.1** A linha deve ter no máximo 80 caractéres

```XML
<!--exemplo bom-->
<Button
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/login_button"
    android:text="@string/login"/>

<!--exemplo ruim-->
<Button    android:layout_width="wrap_content" android:layout_height="wrap_content" android:id="@+id/login_button" android:text="@string/login"/></Button>
```

#### 5. Menu

**5.1** Os menus devem possuir um arquivo .xml um diretório separado para menu
```XML
<!--exemplo bom-->

<!--activity_main.xml-->
<android.support.design.widget.BottomNavigationView
     android:id="@+id/bottom_navigation"
     android:layout_width="match_parent"
     android:layout_height="wrap_content"
     android:layout_alignParentBottom="true"
     app:menu="@menu/menu_bottom_navigation" />

<!--menu_bottom_navigation.xml-->
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <item
        android:id="@+id/action_favorites"
        android:enabled="true"
        android:icon="@drawable/ic_favorite_white_24dp"
        android:title="@string/text_favorites"/>
    <item
        android:id="@+id/action_schedules"
        android:enabled="true"
        android:icon="@drawable/ic_access_time_white_24dp"
        android:title="@string/text_schedules"/>
</menu>
```
