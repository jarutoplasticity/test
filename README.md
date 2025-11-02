ตัวอย่าง repo สำหรับทดสอบ ArgoCD

โครงสร้างไฟล์ที่เพิ่มไว้:

- k8s/deployment.yaml    - Deployment ของตัวอย่าง (nginx)
- k8s/service.yaml       - Service สำหรับ Deployment
- k8s/kustomization.yaml - kustomize entrypoint ที่รวม manifest ข้างต้น
- argocd/application.yaml - ArgoCD Application CR ที่ชี้ไปยัง path `k8s` ใน repo

วิธีใช้งาน (PowerShell)

1) แก้ค่า `repoURL` ใน `argocd/application.yaml` ให้เป็น URL ของ repo ที่คุณจะ push ขึ้น (เช่น https://github.com/<you>/<repo>.git)

2) สร้าง git repo และ push ขึ้น GitHub (ใช้ URL ของคุณ):

```powershell
cd "c:\Users\acer\Desktop\SUT\docker\testCD"
git init
git add .
git commit -m "Add example k8s manifests and ArgoCD Application"
git remote add origin https://github.com/jarutoplasticity/test.git
# ถ้า branch ชื่อ main
git branch -M main
git push -u origin main
```

3) สมัครใช้งาน ArgoCD (สมมติว่า ArgoCD ติดตั้งอยู่ในคลัสเตอร์แล้ว) และ apply manifest ของ Application ไปที่คลัสเตอร์ที่รัน ArgoCD:

```powershell
# ถ้า kubectl ใช้งานได้กับคลัสเตอร์ที่มี ArgoCD
kubectl apply -f argocd/application.yaml -n argocd
```

4) เปิด UI ของ ArgoCD (หรือใช้ `argocd` CLI) เพื่อดูว่า Application ถูกสร้างและซิงก์กับ manifests ใน repo หรือไม่.

หมายเหตุ / เคล็ดลับ
- เปลี่ยน `repoURL` เป็น URL ของ repository จริงก่อน push หรือก่อน `kubectl apply`.
- ถ้า ArgoCD อยู่ใน cluster เดียวกับที่คุณ apply manifest ให้ตรวจสอบ `namespace: argocd` ว่ามีอยู่แล้ว.
- คุณอาจต้องเพิ่ม credentials (เช่น SSH key หรือ personal access token) ให้ ArgoCD เพื่อเข้าถึง private repo.
