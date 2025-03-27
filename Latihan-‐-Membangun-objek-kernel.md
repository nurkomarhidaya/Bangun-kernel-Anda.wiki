Dalam latihan ini, Anda mempelajari cara membangun proyek Semantic Kernel SDK pertama Anda. Anda membuat proyek baru, menambahkan paket NuGet Semantic Kernel SDK, membuat objek kernel, dan menjalankan perintah pertama Anda. Mari kita mulai!

> Anda harus menginstal Visual Studio Code dan .NET Framework 8.0 untuk menyelesaikan langkah-langkah ini. Anda mungkin juga perlu menginstal ekstensi Visual Studio Code C# Dev Kit.

1. Buka Visual Studio Code dan buat proyek baru.
Anda dapat membuat proyek baru dengan membuka Terminal dan menjalankan perintah: dotnet new console -o SKProject

2. Buka terminal di direktori proyek Anda.
Anda dapat membuka terminal dengan mengklik kanan folder proyek Anda dan memilih "Buka di Terminal Terintegrasi"

3. Di Terminal, jalankan perintah berikut untuk menginstal Semantic Kernel SDK:
dotnet add package Microsoft.SemanticKernel --version 1.30.0

4. Masukkan kode berikut untuk membuat kernel:

```
using Microsoft.SemanticKernel;

// Populate values from your OpenAI deployment
var modelId = "gpt-35-turbo-16k";
var endpoint = "";
var apiKey = "";

// Create a kernel with Azure OpenAI chat completion
var builder = Kernel.CreateBuilder().AddAzureOpenAIChatCompletion(modelId, endpoint, apiKey);

// Build the kernel
Kernel kernel = builder.Build();
```
Gunakan nilai titik akhir dan kunci dari penyebaran sumber daya Azure OpenAI Anda.

5. Untuk menguji apakah kernel dan titik akhir Anda berfungsi, masukkan kode berikut:

```
var result = await kernel.InvokePromptAsync("Give me a list of breakfast foods with eggs and cheese");
Console.WriteLine(result);
```

6. Jalankan kode dan periksa apakah Anda melihat respons yang mirip dengan berikut ini:
```
1. Omelette
2. Frittata
3. Breakfast burrito
4. Scrambled eggs with cheese
5. Quiche
6. Huevos rancheros
7. Cheese and egg sandwich
8. Egg and cheese bagel
9. Egg and cheese croissant
10. Baked eggs with cheese
```
Respons berasal dari model Azure OpenAI yang Anda teruskan ke kernel. Semantic Kernel SDK dapat terhubung ke model bahasa besar (LLM) dan menjalankan prompt. Perhatikan seberapa cepat Anda dapat menerima tanggapan dari LLM. Semantic Kernel SDK membuat pembuatan aplikasi pintar menjadi mudah dan efisien.

![image](https://github.com/user-attachments/assets/19e88673-5f92-4b43-9b6f-86dcddde8b67)


