# Why Apps Don't Run Everywhere — Summary

## 🧩 The Main Problem
- An app built (compiled) for one operating system **won't run on another** by default. For example, a Windows `.exe` won't run on macOS.
- One big reason is that **each OS has its own system calls**, the "requests" an app makes to the OS, like "open a file" or "connect to the network."

## 🛠️ 3 Ways to Make an App Run on Multiple OSes

1. **Use an interpreted language** (Python, Ruby)
   - An interpreter reads your code line by line and turns it into native instructions on each OS.
   - ❌ Downside: it's slower than a native app, and you may not get every OS-specific feature.

2. **Use a language with a virtual machine** (Java)
   - Your app runs inside a VM (the JVM), which is part of the language's runtime environment (RTE).
   - The JVM exists for many systems, from mainframes to phones, so "write once, run anywhere" works in theory.
   - ❌ Downside: the same as interpreters (slower, with limited features).

3. **Compile natively and port to each OS**
   - You write the code once using a standard API (like **POSIX** for UNIX-like systems), then compile it separately for each OS.
   - ❌ Downside: porting, testing and debugging take a lot of time, and you repeat them for **every new version**.

## 🚧 Why It's Still Hard
- **App level:** OS libraries offer different APIs, for example for building the UI. An iOS app that uses Apple's UI APIs won't work on Android.
- **Lower-level differences:**
  - **Binary format:** each OS expects executable files to be laid out in its own way.
  - **CPU instruction sets:** Intel x86 and ARM speak different "machine languages."
  - **System calls:** these differ between OSes in their names, numbers, parameters, how they're called and what they return.

## 🤝 Partial Fixes
- **ELF format:** Linux and most UNIX systems share this executable format. It doesn't solve the hardware problem, though, because ELF isn't tied to any one CPU.
- **ABI (Application Binary Interface):**
  - Think of it as an **API, but for compiled binary code** at the hardware level.
  - It defines low-level details like address size, how parameters are passed, how the stack is organized and the sizes of data types.
  - A binary built for one ABI can run on any system that supports that same ABI.
  - ❌ But each ABI is specific to **one OS on one CPU** (for example, ARMv8), so it doesn't help much across platforms.

## ✅ Bottom Line
- An app only runs if it was built for that **specific OS + specific CPU** combination.
- That's why something like **Firefox** takes a huge amount of work to support Windows, macOS, Linux, iOS and Android, sometimes on several CPU types each.

---

💡 **Real-world tie-in:** This is why tools like **Electron**, **React Native** and **Flutter** are popular. They add a layer (much like the interpreter/VM idea) so developers don't have to rewrite their app for each platform. **Docker** is another example: containers run on any machine with the same OS kernel and CPU type, which is why you sometimes need separate `arm64` and `amd64` images.
