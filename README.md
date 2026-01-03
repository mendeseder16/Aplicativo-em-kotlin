# Configuração do Projeto
1. Crie um novo projeto no Android Studio com uma Activity vazia.
2. Adicione as permissões necessárias no arquivo `AndroidManifest.xml` (se necessário).

# Código Kotlin

# 1. `MainActivity.kt`

```kotlin
package com.example.planejadorviagens

import android.content.Intent
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.Spinner
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private lateinit var tipoVeiculo: Spinner
    private lateinit var consumoCombustivel: EditText
    private lateinit var distanciaViagem: EditText
    private lateinit var precoCombustivel: EditText
    private lateinit var calcularButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        tipoVeiculo = findViewById(R.id.tipoVeiculo)
        consumoCombustivel = findViewById(R.id.consumoCombustivel)
        distanciaViagem = findViewById(R.id.distanciaViagem)
        precoCombustivel = findViewById(R.id.precoCombustivel)
        calcularButton = findViewById(R.id.calcularButton)

        calcularButton.setOnClickListener {
            calcularCusto()
        }
    }

    private fun calcularCusto() {
        val consumo = consumoCombustivel.text.toString().toDoubleOrNull()
        val distancia = distanciaViagem.text.toString().toDoubleOrNull()
        val preco = precoCombustivel.text.toString().toDoubleOrNull()

        if (consumo == null || distancia == null || preco == null) {
            Toast.makeText(this, "Por favor, preencha todos os campos corretamente!", Toast.LENGTH_SHORT).show()
            return
        }

        val litrosNecessarios = distancia / consumo
        val custoTotal = litrosNecessarios * preco

        val intent = Intent(this, ResultActivity::class.java).apply {
            putExtra("custoTotal", custoTotal)
            putExtra("litrosNecessarios", litrosNecessarios)
        }
        startActivity(intent)
    }
}
```

# 2. `ResultActivity.kt`

```kotlin
package com.example.planejadorviagens

import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class ResultActivity : AppCompatActivity() {

    private lateinit var resultadoCusto: TextView
    private lateinit var resultadoLitros: TextView
    private lateinit var novaViagemButton: Button

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_result)

        resultadoCusto = findViewById(R.id.resultadoCusto)
        resultadoLitros = findViewById(R.id.resultadoLitros)
        novaViagemButton = findViewById(R.id.novaViagemButton)

        val custoTotal = intent.getDoubleExtra("custoTotal", 0.0)
        val litrosNecessarios = intent.getDoubleExtra("litrosNecessarios", 0.0)

        resultadoCusto.text = String.format("Custo Total: R$ %.2f", custoTotal)
        resultadoLitros.text = String.format("Litros Necessários: %.2f", litrosNecessarios)

        novaViagemButton.setOnClickListener {
            finish() // Volta para a tela anterior
        }
    }
}
```

# 3. Layouts XML

- `activity_main.xml`

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <Spinner
        android:id="@+id/tipoVeiculo"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

    <EditText
        android:id="@+id/consumoCombustivel"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Consumo (km/l)"
        android:inputType="numberDecimal" />

    <EditText
        android:id="@+id/distanciaViagem"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Distância (km)"
        android:inputType="numberDecimal" />

    <EditText
        android:id="@+id/precoCombustivel"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Preço do Combustível (R$)"
        android:inputType="numberDecimal" />

    <Button
        android:id="@+id/calcularButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Calcular Custo" />

</LinearLayout>
```

- `activity_result.xml`

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/resultadoCusto"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="24sp" />

    <TextView
        android:id="@+id/resultadoLitros"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="24sp" />

    <Button
        android:id="@+id/novaViagemButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Nova Viagem" />

</LinearLayout>
```

# Conclusão

Este é um exemplo básico para começar. Você pode aprimorar o aplicativo com validações adicionais, animações, temas e muito mais. Além disso, considere usar um sistema de armazenamento para permitir que os usuários salvem suas viagens.
