# Cara membangun kernel Anda

Menggunakan Semantic Kernel SDK membutuhkan penyiapan minimal. Untuk mulai membuat agen AI Anda sendiri, Anda hanya memerlukan paket SDK dan titik akhir untuk layanan model bahasa besar (LLM). SDK menggunakan titik akhir ini untuk terhubung ke LLM dan menjalankan perintah. Semantic Kernel SDK mendukung HuggingFace, OpenAI, dan Azure OpenAI LLM. Untuk contoh ini, kami menggunakan Azure OpenAI.

Langkah-langkah untuk mulai menggunakan Semantic Kernel SDK adalah:

1. Instal SDK Kernel Semantik.
Di Visual Studio Code, Anda dapat menggunakan perintah: dotnet add package Microsoft.SemanticKernel --version 1.30.0
2. Navigasikan ke portal Microsoft Azure.
3. Buat sumber daya Azure OpenAI baru jika Anda belum memilikinya.
4. Buat penyebaran untuk model yang ingin Anda gunakan.
5. Ambil kunci dan titik akhir Anda.
6. Tambahkan kunci dan titik akhir Anda ke layanan pembuat kernel.

```
using Microsoft.SemanticKernel;

// Populate values from your OpenAI deployment
var modelId = "";
var endpoint = "";
var apiKey = "";

// Create a kernel with Azure OpenAI chat completion
var builder = Kernel.CreateBuilder().AddAzureOpenAIChatCompletion(modelId, endpoint, apiKey);

// Build the kernel
Kernel kernel = builder.Build();
```

Dalam latihan berikut, Anda dapat berlatih menyiapkan proyek kernel semantik Anda sendiri.

