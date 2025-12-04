
Tato stránka popisuje všechny layouty použité v aplikaci **Image Editor**.  
Každá část obsahuje popis rozvržení a kompletní XML kód, který lze přímo použít nebo upravit.

---

# 📌 3.1 Layout hlavní obrazovky – `activity_main.xml`

Tento layout obsahuje:

- nadpis a tlačítko pro vstup do galerie,
- náhled obrázku v CardView,
- panel s ovládacími prvky (jas, kontrast, sytost, černobílý režim, reset),
- tlačítko pro výběr obrázku,
- tlačítko pro uložení upravené fotografie.

### **XML kód**
<details>
  <summary><strong>📄 Klikni pro zobrazení kódu
```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#F4F4F4"
    android:fillViewport="true">

    <androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/main"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:padding="20dp"
        tools:context=".MainActivity">

        <!-- HLAVNÍ NADPIS + TLAČÍTKO GALERIE -->
        <TextView
            android:id="@+id/tvTitle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:text="📷 Editor Obrázků"
            android:textColor="#1A1A1A"
            android:textSize="26sp"
            android:fontFamily="sans-serif-medium"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toStartOf="@+id/btnGallery"
            app:layout_constraintHorizontal_chainStyle="packed"/>

        <Button
            android:id="@+id/btnGallery"
            android:layout_width="wrap_content"
            android:layout_height="40dp"
            android:text="🖼️ Galerie"
            android:textSize="14sp"
            android:paddingHorizontal="14dp"
            android:backgroundTint="#FF7043"
            android:textColor="@android:color/white"
            app:layout_constraintTop_toTopOf="@id/tvTitle"
            app:layout_constraintBottom_toBottomOf="@id/tvTitle"
            app:layout_constraintEnd_toEndOf="parent" />

        <!-- NÁHLEDOVÁ KARTA -->
        <androidx.cardview.widget.CardView
            android:id="@+id/cardImage"
            android:layout_width="0dp"
            android:layout_height="300dp"
            android:layout_marginTop="20dp"
            app:cardElevation="5dp"
            app:cardCornerRadius="14dp"
            app:layout_constraintTop_toBottomOf="@id/tvTitle"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent">

            <ImageView
                android:id="@+id/ivImage"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:scaleType="fitCenter"
                android:background="#E0E0E0"
                android:contentDescription="Obrázek k úpravě"
                tools:srcCompat="@tools:sample/backgrounds/scenic" />
        </androidx.cardview.widget.CardView>

        <!-- OVLÁDACÍ PANEL -->
        <androidx.cardview.widget.CardView
            android:id="@+id/controlsContainer"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_marginTop="20dp"
            android:layout_marginBottom="30dp"
            app:cardCornerRadius="14dp"
            app:cardElevation="3dp"
            app:layout_constraintTop_toBottomOf="@id/cardImage"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent">

            <LinearLayout
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:orientation="vertical"
                android:padding="20dp"
                android:dividerPadding="8dp"
                android:showDividers="none">

                <!-- Vybrat obrázek -->
                <Button
                    android:id="@+id/btnTakeImage"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:text="📁 Vybrat obrázek"
                    android:textColor="@android:color/white"
                    android:textSize="16sp"
                    android:padding="12dp"
                    android:backgroundTint="#3F51B5"
                    android:fontFamily="sans-serif-medium"
                    android:layout_marginBottom="18dp"/>

                <!-- SLIDERY -->
                <!-- JAS -->
                <TextView
                    android:id="@+id/tvBrightnessLabel"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="☀️ Jas"
                    android:textSize="15sp"
                    android:textColor="#333"
                    android:layout_marginBottom="4dp"
                    android:fontFamily="sans-serif-medium"/>

                <SeekBar
                    android:id="@+id/seekBarBrightness"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:max="200"
                    android:progress="100"/>

                <TextView
                    android:id="@+id/tvBrightnessValue"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Jas: 0%"
                    android:textColor="#777"
                    android:layout_marginBottom="16dp"/>

                <!-- KONTRAST -->
                <TextView
                    android:id="@+id/tvContrastLabel"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="◐ Kontrast"
                    android:textSize="15sp"
                    android:textColor="#333"
                    android:fontFamily="sans-serif-medium"/>

                <SeekBar
                    android:id="@+id/seekBarContrast"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:max="100"
                    android:progress="50"/>

                <TextView
                    android:id="@+id/tvContrastValue"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Kontrast: 1.00x"
                    android:textColor="#777"
                    android:layout_marginBottom="16dp"/>

                <!-- SYTOST -->
                <TextView
                    android:id="@+id/tvSaturationLabel"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="🎨 Sytost barev"
                    android:textSize="15sp"
                    android:textColor="#333"
                    android:fontFamily="sans-serif-medium"/>

                <SeekBar
                    android:id="@+id/seekBarSaturation"
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:max="200"
                    android:progress="100"/>

                <TextView
                    android:id="@+id/tvSaturationValue"
                    android:layout_width="wrap_content"
                    android:layout_height="wrap_content"
                    android:text="Sytost: 100%"
                    android:textColor="#777"
                    android:layout_marginBottom="20dp"/>

                <!-- TLAČÍTKA DOLE -->
                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="horizontal"
                    android:gravity="center"
                    android:layout_marginBottom="12dp">

                    <Button
                        android:id="@+id/btnGrayscale"
                        android:layout_width="0dp"
                        android:layout_height="48dp"
                        android:layout_weight="1"
                        android:text="⚫ Černobílý"
                        android:backgroundTint="#546E7A"
                        android:textColor="@android:color/white"
                        android:textSize="14sp"
                        android:layout_marginEnd="6dp"/>

                    <Button
                        android:id="@+id/btnReset"
                        android:layout_width="0dp"
                        android:layout_height="48dp"
                        android:layout_weight="1"
                        android:text="↺ Reset"
                        android:backgroundTint="#FFA726"
                        android:textColor="@android:color/white"
                        android:textSize="14sp"
                        android:layout_marginStart="6dp"/>
                </LinearLayout>

                <!-- Uložit -->
                <Button
                    android:id="@+id/btnSave"
                    android:layout_width="match_parent"
                    android:layout_height="50dp"
                    android:text="💾 ULOŽIT FOTOGRAFII"
                    android:textColor="@android:color/white"
                    android:backgroundTint="#43A047"
                    android:textStyle="bold"
                    android:textSize="15sp"
                    android:fontFamily="sans-serif-medium"/>
            </LinearLayout>
        </androidx.cardview.widget.CardView>

    </androidx.constraintlayout.widget.ConstraintLayout>
</ScrollView>
```
</strong></summary>

# 📌 3.2 Layout galerie - `activity_gallery.xml`

Tento layout představuje uživatelské rozhraní galerie, kde se zobrazují všechny uložené a upravené obrázky.  
Obsahuje:

- tlačítko pro návrat zpět,
- počet uložených obrázků,
- informaci o prázdné galerii,
- seznam obrázků zobrazený pomocí `RecyclerView`.

### **XML kód**

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp"
    android:background="#F4F4F4"
    tools:context=".GalleryActivity">

    <!-- Zpět -->
    <Button
        android:id="@+id/btnBack"
        android:layout_width="wrap_content"
        android:layout_height="40dp"
        android:text="← Zpět"
        android:textSize="14sp"
        android:paddingHorizontal="14dp"
        android:backgroundTint="#546E7A"
        android:textColor="@android:color/white"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <!-- Počet obrázků -->
    <TextView
        android:id="@+id/tvImageCount"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Celkem obrázků: 0"
        android:textSize="15sp"
        android:textColor="#333"
        android:fontFamily="sans-serif-medium"
        app:layout_constraintTop_toTopOf="@id/btnBack"
        app:layout_constraintBottom_toBottomOf="@id/btnBack"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- Prázdná galerie -->
    <TextView
        android:id="@+id/tvEmptyMessage"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="🖼️ Nejsou zde uložené žádné obrázky"
        android:textSize="17sp"
        android:textColor="#888888"
        android:visibility="gone"
        app:layout_constraintTop_toBottomOf="@id/btnBack"
        app:layout_constraintStart_toStartOf="parent"
        android:layout_marginTop="30dp"
        android:layout_marginStart="8dp" />

    <!-- Seznam obrázků -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rvImages"
        android:layout_width="379dp"
        android:layout_height="620dp"
        android:padding="6dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvImageCount"
        app:layout_constraintVertical_bias="0.693" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

# 📌 3.3 Layout položky obrázku - `item_image.xml`

Tento layout definuje vzhled jedné položky v galerii.  
Každý obrázek je zobrazen uvnitř **CardView** a obsahuje:

- miniaturu obrázku,
- název souboru,
- zkrácené ID uložené položky,
- datum uložení,
- dvě akční tlačítka (upravit / smazat).

Tento layout je použit v `RecyclerView` adaptérech v rámci `GalleryActivity`.

---
### **XML kód**

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.cardview.widget.CardView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_margin="10dp"
    app:cardElevation="6dp"
    app:cardCornerRadius="14dp"
    android:foreground="?attr/selectableItemBackground">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="12dp">

        <!-- Náhled obrázku -->
        <ImageView
            android:id="@+id/ivThumbnail"
            android:layout_width="match_parent"
            android:layout_height="160dp"
            android:scaleType="centerCrop"
            android:background="#E5E5E5"
            android:clipToOutline="true"
            android:contentDescription="Náhled obrázku"
            android:outlineProvider="bounds"
            android:adjustViewBounds="true" />

        <!-- Název -->
        <TextView
            android:id="@+id/tvImageName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="IMG_20240101.jpg"
            android:textStyle="bold"
            android:textColor="#1A1A1A"
            android:textSize="15sp"
            android:maxLines="1"
            android:ellipsize="end"
            android:layout_marginTop="10dp"
            android:fontFamily="sans-serif-medium" />

        <!-- ID -->
        <TextView
            android:id="@+id/tvImageId"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="ID: abc123..."
            android:textSize="12sp"
            android:textColor="#777"
            android:layout_marginTop="3dp"
            android:fontFamily="sans-serif" />

        <!-- Datum -->
        <TextView
            android:id="@+id/tvImageDate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="01.01.2024 12:00"
            android:textSize="12sp"
            android:textColor="#999"
            android:layout_marginTop="2dp"
            android:fontFamily="sans-serif" />

        <!-- Tlačítka -->
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal"
            android:gravity="center"
            android:layout_marginTop="12dp">

            <Button
                android:id="@+id/btnEdit"
                android:layout_width="0dp"
                android:layout_height="42dp"
                android:layout_weight="1"
                android:text="✏️"
                android:textSize="13sp"
                android:backgroundTint="#009688"
                android:textColor="@android:color/white"
                android:fontFamily="sans-serif-medium"
                android:layout_marginEnd="6dp"
                android:padding="6dp" />

            <Button
                android:id="@+id/btnDelete"
                android:layout_width="0dp"
                android:layout_height="42dp"
                android:layout_weight="1"
                android:text="🗑️"
                android:textSize="13sp"
                android:backgroundTint="#E53935"
                android:textColor="@android:color/white"
                android:fontFamily="sans-serif-medium"
                android:layout_marginStart="6dp"
                android:padding="6dp" />
        </LinearLayout>
    </LinearLayout>

</androidx.cardview.widget.CardView>

```