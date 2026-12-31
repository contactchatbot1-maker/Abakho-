<!DOCTYPE html>
<html lang="ar" dir="rtl">
<meta charset="UTF-8">
<title>Abakho 🐞</title>
<style>
body {
  background:#101820;
  display:grid;
  place-items:center;
  height:90vh;
}
button {
  background:#26945b;
  color:white;
  border:0;
  border-radius:15px;
  padding:20px 45px;
  font-size:22px;
}
</style>

<button id="start">⬇ تنزيلات 🐞</button>
<p id="status"></p>

<script>
const TOTAL = 100000;
const BATCH = 50; // عدد الملفات في كل دفعة (كل تحديث)

let count = parseInt(localStorage.getItem("abakho_count") || "0", 10);

async function runBatch() {
  const status = document.getElementById("status");

  if (count >= TOTAL) {
    status.textContent = `اكتمل: ${count} من ${TOTAL}`;
    return;
  }

  const end = Math.min(count + BATCH, TOTAL);

  const a = document.createElement("a");
  a.style.display = "none";
  document.body.appendChild(a);

  for (let i = count; i < end; i++) {
    const data = crypto.getRandomValues(new Uint8Array(1024));
    const blob = new Blob([data], {type:"text/plain"});
    const url = URL.createObjectURL(blob);
    a.href = url;
    a.download = `Abakho_${i + 1}.txt`;
    a.click();
    URL.revokeObjectURL(url);
    count = i + 1;
    localStorage.setItem("abakho_count", String(count));
    status.textContent = `تم بدء ${count} من ${TOTAL}`;
  }

  document.body.removeChild(a);
}

// تشغيل الدفعة تلقائيًا عند كل تحديث للصفحة
window.addEventListener("load", runBatch);

// زر إعادة التحديث لتنزيل الدفعة التالية
document.getElementById("start").onclick = function() {
  location.reload();
};
</script>
</html>
