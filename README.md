local ok, R = pcall(function() return loadstring(game:HttpGet("https://sirius.menu/rayfield"))() end)
if not ok or not R then return end
local W = R:CreateWindow({Name="Neymar Hub | Pro",KeySystem=false})
local P=game:GetService("Players") local RS=game:GetService("RunService") local UIS=game:GetService("UserInputService")
local CAS=game:GetService("ContextActionService") local WS=game:GetService("Workspace") local L=game:GetService("Lighting")
local T=WS:FindFirstChildOfClass("Terrain") local p=P.LocalPlayer
local S={
AutoFollow=false,LockedWalkSpeed=23,FollowOverride=true,ANTTBypass=true,ANTTMaxSpeed=23,
FLeg=false,RLeg=false,FHead=false,FTorso=false,ReachSize=3,OX=0,OY=0,OZ=0,Vis=false,
AutoDisableReach=true,ReachSafe=true,ReachSafeDist=70,FFlagActive=false,FFlagButton=Enum.KeyCode.ButtonR1,
FPSBoostActive=false,AllGrayActive=false,PerfActive=false,PingActive=false,
KorbloxOn=false,HeadlessOn=false,ShiftStyle="Nenhum",ShiftBtn=Enum.KeyCode.ButtonL3,ShiftBall=true,
AutoReact=false,ReactForce=45,ReactRange=4,ReactCD=0.2,ReactPreset="Normal",
HookKick=false,AutoAim=true,GuidedSpeed=180,GuidedYBoost=0,PowerMin=65,PowerMax=95,SpinMax=0.85,
GkReact=false,GkRange=45,Animation="Rock'n'roll Star",Hash="NeverFearTruth",FallbackDir=Vector3.new(4000000,350,4000000)}local function applyReactPreset()
 if S.ReactPreset=="Agressivo" then S.ReactForce=65 S.ReactRange=5 S.ReactCD=0.15
 elseif S.ReactPreset=="Suave" then S.ReactForce=25 S.ReactRange=3.5 S.ReactCD=0.3
 elseif S.ReactPreset=="Grudar" then S.ReactForce=12 S.ReactRange=6 S.ReactCD=0.1
 else S.ReactForce=45 S.ReactRange=4 S.ReactCD=0.2 end
end--[[Neymar Hub | TPS Street Soccer - PARTE 2]]
RS.Heartbeat:Connect(function()
 if not S.AutoReact then return end
 if os.clock()-lastTouch<S.ReactCD then return end
 local c=p.Character local h=c and c:FindFirstChildOfClass("Humanoid") local hrp=c and c:FindFirstChild("HumanoidRootPart") local b=getBall() if not(h and hrp and b) then return end
 if (hrp.Position-b.Position).Magnitude>S.ReactRange then return end
 lastTouch=os.clock()
 local dir=h.MoveDirection if dir.Magnitude<0.1 then dir=WS.CurrentCamera.CFrame.LookVector end
 dir=Vector3.new(dir.X,0,dir.Z).Unit
 pcall(function()
  if b:GetNetworkOwner()~=p then b:SetNetworkOwner(p) end
  if S.ReactPreset=="Grudar" then b.AssemblyLinearVelocity=Vector3.new(dir.X*S.ReactForce,b.AssemblyLinearVelocity.Y,dir.Z*S.ReactForce)
  else b.AssemblyLinearVelocity=Vector3.new(dir.X*S.ReactForce,b.AssemblyLinearVelocity.Y+(S.ReactPreset=="Agressivo" and 5 or 0),dir.Z*S.ReactForce) end
 end)
end)
local function applyGuidedShot(ball,tgt,sp)
 if not ball or not ball:IsA("BasePart") or typeof(tgt)~="Vector3" or typeof(sp)~="number" or sp<=0 then return false end
 local dx,dy,dz=tgt.X-ball.Position.X,tgt.Y-ball.Position.Y,tgt.Z-ball.Position.Z local d=math.sqrt(dx*dx+dy*dy+dz*dz)
 if d<0.001 then pcall(function() ball.AssemblyLinearVelocity=Vector3.new(sp,0,0) end) return true end
 local v=Vector3.new((dx/d)*sp,(dy/d)*sp+(S.GuidedYBoost or 0),(dz/d)*sp)
 pcall(function() if ball:GetNetworkOwner()~=p then ball:SetNetworkOwner(p) end end)
 pcall(function() ball.AssemblyLinearVelocity=v end) return true
end
local lastKick=0
local function canKick() return os.clock()-lastKick>=rnd(1.2,2.4) end
pcall(function()
 local oldN=hookmetamethod(game,"__namecall")
 hookmetamethod(game,"__namecall",newcclosure(function(self,...)
  local m=getnamecallmethod()
  if not checkcaller() and m=="FireServer" and self.Name=="Kick" and self.Parent and self.Parent.Name=="System" then
   local args={...} if #args>=10 then
    if S.HookKick and S.AutoAim and canKick() then local g=getEnemyGoal() if g then lastKick=os.clock()
     if typeof(args[4])=="Vector3" then args[4]=g.Position+rvec(3) end
     if typeof(args[3])=="number" then local jp=math.clamp(args[3]+rnd(-8,8),40,100) args[3]=jp if typeof(args[10])=="string" then args[10]=string.format("power=%d/100",jp) end end
     if typeof(args[7])=="number" then args[7]=math.clamp(args[7]+rnd(-0.15,0.15),-S.SpinMax,S.SpinMax) end
    end end
   end
  end
  return oldN(self,...)
 end))
end)
local lastSave=0
RS.Heartbeat:Connect(function()
 if not S.GkReact then return end if os.clock()-lastSave<1.5 then return end
 local c=p.Character local hrp=c and c:FindFirstChild("HumanoidRootPart") local b=getBall() if not(hrp and b) then return end
 local gs=getAllGoals() if #gs==0 then return end local cl,md
 for _,g in ipairs(gs) do local d=(g.Position-hrp.Position).Magnitude if not md or d<md then cl=g md=d end end
 if not cl or md>S.GkRange then return end if (b.Position-cl.Position).Magnitude>50 then return end
 lastSave=os.clock()
 local sys=WS:FindFirstChild("FE") and WS.FE:FindFirstChild("System") local sr=sys and sys:FindFirstChild("Save")
 if sr and sr:IsA("RemoteEvent") then pcall(function() sr:FireServer(p.UserId,b,S.Animation,S.Hash,"power=100/100") end) end
end)
local SLact=false local slConn,slGui,sAR,sCT,sMB=nil,nil,nil,nil,nil
local function buildSL(style)
 if slGui then slGui:Destroy() slGui=nil end if not S.ShiftBall then return end
 local gui=Instance.new("ScreenGui") gui.Name="NeymarShiftHUD" gui.ResetOnSpawn=false gui.IgnoreGuiInset=true gui.DisplayOrder=999 gui.Parent=p:WaitForChild("PlayerGui") slGui=gui
 if style=="PC Classico" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,64,0,64) f.Position=UDim2.new(0.5,-32,0.5,-32) f.BackgroundColor3=Color3.fromRGB(20,20,20) f.BackgroundTransparency=0.35 f.Parent=gui
  local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=f local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(255,255,255) s.Thickness=3 s.Transparency=0.1 s.Parent=f
  local a=Instance.new("TextLabel") a.Size=UDim2.new(1,0,1,0) a.BackgroundTransparency=1 a.Text="⇧" a.TextColor3=Color3.fromRGB(255,255,255) a.TextScaled=true a.Font=Enum.Font.GothamBold a.Parent=f
 elseif style=="Bolinha do Vídeo" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,70,0,70) f.Position=UDim2.new(0.5,-35,0.5,-35) f.BackgroundColor3=Color3.fromRGB(240,240,240) f.BackgroundTransparency=0.7 f.Parent=gui
  local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=f local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(0,0,0) s.Thickness=3 s.Parent=f
  local i=Instance.new("Frame") i.Size=UDim2.new(0.5,0,0.5,0) i.Position=UDim2.new(0.25,0,0.25,0) i.BackgroundColor3=Color3.fromRGB(130,10,209) i.BackgroundTransparency=0.3 i.Parent=f
  local c2=Instance.new("UICorner") c2.CornerRadius=UDim.new(1,0) c2.Parent=i
  local d=Instance.new("Frame") d.Size=UDim2.new(0.18,0,0.18,0) d.Position=UDim2.new(0.41,0,0.41,0) d.BackgroundColor3=Color3.fromRGB(20,20,20) d.Parent=f
  local c3=Instance.new("UICorner") c3.CornerRadius=UDim.new(1,0) c3.Parent=d
 elseif style=="Mira Alvo" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,80,0,80) f.Position=UDim2.new(0.5,-40,0.5,-40) f.BackgroundTransparency=1 f.Parent=gui
  local h=Instance.new("Frame") h.Size=UDim2.new(1,0,0,3) h.Position=UDim2.new(0,0,0.5,-1.5) h.BackgroundColor3=Color3.fromRGB(130,10,209) h.Parent=f
  local v=Instance.new("Frame") v.Size=UDim2.new(0,3,1,0) v.Position=UDim2.new(0.5,-1.5,0,0) v.BackgroundColor3=Color3.fromRGB(130,10,209) v.Parent=f
  local ci=Instance.new("Frame") ci.Size=UDim2.new(0,36,0,36) ci.Position=UDim2.new(0.5,-18,0.5,-18) ci.BackgroundTransparency=1 ci.Parent=f
  local cc=Instance.new("UICorner") cc.CornerRadius=UDim.new(1,0) cc.Parent=ci local ss=Instance.new("UIStroke") ss.Color=Color3.fromRGB(130,10,209) ss.Thickness=2 ss.Parent=ci
 elseif style=="Anel Duplo" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,90,0,90) f.Position=UDim2.new(0.5,-45,0.5,-45) f.BackgroundTransparency=1 f.Parent=gui
  local r1=Instance.new("Frame") r1.Size=UDim2.new(1,0,1,0) r1.BackgroundTransparency=1 r1.Parent=f local c1=Instance.new("UICorner") c1.CornerRadius=UDim.new(1,0) c1.Parent=r1 local s1=Instance.new("UIStroke") s1.Color=Color3.fromRGB(255,255,255) s1.Thickness=3 s1.Transparency=0.2 s1.Parent=r1
  local r2=Instance.new("Frame") r2.Size=UDim2.new(0.6,0,0.6,0) r2.Position=UDim2.new(0.2,0,0.2,0) r2.BackgroundTransparency=1 r2.Parent=f local c2=Instance.new("UICorner") c2.CornerRadius=UDim.new(1,0) c2.Parent=r2 local s2=Instance.new("UIStroke") s2.Color=Color3.fromRGB(130,10,209) s2.Thickness=3 s2.Parent=r2
 elseif style=="Círculo Simples" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,60,0,60) f.Position=UDim2.new(0.5,-30,0.5,-30) f.BackgroundTransparency=1 f.Parent=gui local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=f local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(130,10,209) s.Thickness=3 s.Parent=f
 elseif style=="Ponto" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,14,0,14) f.Position=UDim2.new(0.5,-7,0.5,-7) f.BackgroundColor3=Color3.fromRGB(130,10,209) f.Parent=gui local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=f
 elseif style=="Círculo Sólido" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,50,0,50) f.Position=UDim2.new(0.5,-25,0.5,-25) f.BackgroundColor3=Color3.fromRGB(130,10,209) f.BackgroundTransparency=0.4 f.Parent=gui local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=f local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(0,0,0) s.Thickness=3 s.Parent=f
 elseif style=="Bolinha Pulsante" then
  local f=Instance.new("Frame") f.Size=UDim2.new(0,70,0,70) f.Position=UDim2.new(0.5,-35,0.5,-35) f.BackgroundTransparency=1 f.Parent=gui
  local rg=Instance.new("Frame") rg.Name="PulseRing" rg.Size=UDim2.new(1,0,1,0) rg.BackgroundTransparency=1 rg.Parent=f local c=Instance.new("UICorner") c.CornerRadius=UDim.new(1,0) c.Parent=rg local s=Instance.new("UIStroke") s.Color=Color3.fromRGB(130,10,209) s.Thickness=3 s.Parent=rg
  local d=Instance.new("Frame") d.Size=UDim2.new(0.25,0,0.25,0) d.Position=UDim2.new(0.375,0,0.375,0) d.BackgroundColor3=Color3.fromRGB(130,10,209) d.Parent=f local c2=Instance.new("UICorner") c2.CornerRadius=UDim.new(1,0) c2.Parent=d
 end
end
local function startSL(style)
 if SLact then stopSL() end SLact=true
 local c=p.Character local h=c and c:FindFirstChildOfClass("Humanoid") if not h then return end
 sCT=WS.CurrentCamera.CameraType sAR=h.AutoRotate sMB=UIS.MouseBehavior
 WS.CurrentCamera.CameraType=Enum.CameraType.Custom h.AutoRotate=true
 if UIS.MouseEnabled then UIS.MouseBehavior=Enum.MouseBehavior.LockCenter end
 buildSL(style)
 if style=="Bolinha Pulsante" then slConn=RS.RenderStepped:Connect(function() if slGui then local rg=slGui:FindFirstChild("PulseRing",true) if rg then local t=tick()%1 local sz=1+math.sin(t*math.pi*2)*0.3 rg.Size=UDim2.new(sz,0,sz,0) rg.Position=UDim2.new(0.5-sz/2,0,0.5-sz/2,0) end end end) end
end
function stopSL()
 if not SLact then return end SLact=false
 if slConn then slConn:Disconnect() slConn=nil end if slGui then slGui:Destroy() slGui=nil end
 local c=p.Character local h=c and c:FindFirstChildOfClass("Humanoid") if h and sAR~=nil then h.AutoRotate=sAR end
 if sCT then WS.CurrentCamera.CameraType=sCT end if sMB then UIS.MouseBehavior=sMB end sCT=nil sAR=nil sMB=nil
end
UIS.InputBegan:Connect(function(i,gp) if gp then return end if i.KeyCode==S.ShiftBtn then
 if SLact then stopSL() R:Notify({Title="Shift Lock",Content="OFF",Duration=1.5})
 else if S.ShiftStyle=="Nenhum" then R:Notify({Title="Shift Lock",Content="Escolha um estilo",Duration=2}) return end
  startSL(S.ShiftStyle) R:Notify({Title="Shift Lock",Content="ON: "..S.ShiftStyle,Duration=1.5}) end
end end)
local lastFT=0
UIS.InputBegan:Connect(function(i,gp) if gp then return end if i.KeyCode==S.FFlagButton and tick()-lastFT>0.5 then lastFT=tick() S.FFlagActive=not S.FFlagActive applyFlat(S.FFlagActive) end end)
local hT=W:CreateTab("Home",nil) hT:CreateParagraph({Title="Info",Content="Neymar Hub Full | DPad: ← Reach → Follow ↑↓ Tam"})
local hp=W:CreateTab("Helpers",nil) hp:CreateSection("Auto Seguir Bola")
hp:CreateToggle({Name="Auto Seguir Bola (23)",CurrentValue=false,Callback=function(v) S.AutoFollow=v R:Notify({Title="Auto Seguir",Content=v and "ON" or "OFF",Duration=2}) end})
hp:CreateToggle({Name="Deixar eu controlar quando ando",CurrentValue=true,Callback=function(v) S.FollowOverride=v end})
local bp=W:CreateTab("Bypass",nil) bp:CreateSection("ANTT")
bp:CreateToggle({Name="Bypass ANTT",CurrentValue=true,Callback=function(v) S.ANTTBypass=v end})
bp:CreateSlider({Name="Limite WalkSpeed",Range={16,40},Increment=1,CurrentValue=23,Callback=function(v) S.ANTTMaxSpeed=v S.LockedWalkSpeed=v end})
local rt=W:CreateTab("React",nil) rt:CreateSection("Ball React")
rt:CreateDropdown({Name="Preset",Options={"Normal","Agressivo","Suave","Grudar"},CurrentOption="Normal",Callback=function(o) S.ReactPreset=o applyReactPreset() end})
rt:CreateToggle({Name="Auto React",CurrentValue=false,Callback=function(v) S.AutoReact=v end})
rt:CreateSlider({Name="Força",Range={5,80},Increment=1,CurrentValue=45,Callback=function(v) S.ReactForce=v end})
rt:CreateSlider({Name="Alcance",Range={2,10},Increment=0.5,CurrentValue=4,Callback=function(v) S.ReactRange=v end})
rt:CreateSection("Kick React")
rt:CreateToggle({Name="Hook Chute",CurrentValue=false,Callback=function(v) S.HookKick=v end})
rt:CreateToggle({Name="Auto Aim",CurrentValue=true,Callback=function(v) S.AutoAim=v end})
rt:CreateSlider({Name="Vel. Chute Físico",Range={100,400},Increment=10,CurrentValue=180,Callback=function(v) S.GuidedSpeed=v end})
rt:CreateSection("GK React")
rt:CreateToggle({Name="Auto Save",CurrentValue=false,Callback=function(v) S.GkReact=v end})
rt:CreateSlider({Name="Raio Defesa",Range={20,100},Increment=5,CurrentValue=45,Callback=function(v) S.GkRange=v end})
local pf=W:CreateTab("Performance",nil) pf:CreateSection("CPU/GPU")
pf:CreateToggle({Name="Performance Flags",CurrentValue=false,Callback=function(v) S.PerfActive=v applyPerf(v) end})
pf:CreateSection("Ping")
pf:CreateToggle({Name="Ping Preset",CurrentValue=false,Callback=function(v) S.PingActive=v applyPing(v) end})
pf:CreateSection("FPS Boost")
pf:CreateToggle({Name="FPS Boost",CurrentValue=false,Callback=function(v) S.FPSBoostActive=v toggleFPS(v) end})
local vt=W:CreateTab("Visuais",nil) vt:CreateSection("Flags")
vt:CreateToggle({Name="Visual Flat (Azul/Marrom)",CurrentValue=false,Callback=function(v) S.FFlagActive=v applyFlat(v) end})
vt:CreateToggle({Name="TUDO CINZA",CurrentValue=false,Callback=function(v) S.AllGrayActive=v applyGray(v) end})
vt:CreateButton({Name="Rejoin",Callback=function() pcall(function() game:GetService("TeleportService"):Teleport(game.PlaceId,p) end) end})
local st=W:CreateTab("Shift Locks",nil) st:CreateSection("Estilo")
st:CreateDropdown({Name="Estilo",Options={"Nenhum","PC Classico","Bolinha do Vídeo","Mira Alvo","Anel Duplo","Círculo Simples","Ponto","Círculo Sólido","Bolinha Pulsante"},CurrentOption="PC Classico",Callback=function(o) S.ShiftStyle=o end})
st:CreateToggle({Name="Ativar Shift Lock",CurrentValue=false,Callback=function(v) if v then if S.ShiftStyle=="Nenhum" then S.ShiftStyle="PC Classico" end startSL(S.ShiftStyle) else stopSL() end end})
st:CreateToggle({Name="Mostrar Bolinha",CurrentValue=true,Callback=function(v) S.ShiftBall=v end})
st:CreateDropdown({Name="Botão",Options={"ButtonL3","ButtonR3","ButtonL1","ButtonR1","ButtonA","ButtonB"},CurrentOption="ButtonL3",Callback=function(o) local m={ButtonL3=Enum.KeyCode.ButtonL3,ButtonR3=Enum.KeyCode.ButtonR3,ButtonL1=Enum.KeyCode.ButtonL1,ButtonR1=Enum.KeyCode.ButtonR1,ButtonA=Enum.KeyCode.ButtonA,ButtonB=Enum.KeyCode.ButtonB} S.ShiftBtn=m[o] or Enum.KeyCode.ButtonL3 end})
local rc=W:CreateTab("Reach",nil) rc:CreateSection("Partes")
rc:CreateToggle({Name="Pé Esquerdo",Callback=function(v) S.FLeg=v end})
rc:CreateToggle({Name="Pé Direito",Callback=function(v) S.RLeg=v end})
rc:CreateToggle({Name="Cabeça",Callback=function(v) S.FHead=v end})
rc:CreateToggle({Name="Peito",Callback=function(v) S.FTorso=v end})
rc:CreateSection("Ajustes")
rc:CreateSlider({Name="Tamanho",Range={1,35},Increment=1,CurrentValue=3,Callback=function(v) S.ReachSize=v end})
rc:CreateSlider({Name="Off X",Range={-35,35},Increment=1,CurrentValue=0,Callback=function(v) S.OX=v end})
rc:CreateSlider({Name="Off Y",Range={-35,35},Increment=1,CurrentValue=0,Callback=function(v) S.OY=v end})
rc:CreateSlider({Name="Off Z",Range={-35,35},Increment=1,CurrentValue=0,Callback=function(v) S.OZ=v end})
rc:CreateToggle({Name="Visual",CurrentValue=false,Callback=function(v) S.Vis=v end})
rc:CreateSection("Proteções")
rc:CreateToggle({Name="Auto Desligar Parado",CurrentValue=true,Callback=function(v) S.AutoDisableReach=v end})
rc:CreateToggle({Name="Reach Safe",CurrentValue=true,Callback=function(v) S.ReachSafe=v end})
rc:CreateSlider({Name="Safe Dist",Range={10,70},Increment=5,CurrentValue=70,Callback=function(v) S.ReachSafeDist=v end})
local av=W:CreateTab("Avatar",nil) av:CreateSection("Stealer")
local ai=""
av:CreateInput({Name="Username",PlaceholderText="Nome...",Callback=function(v) ai=v end})
av:CreateButton({Name="Roubar Avatar",Callback=function() if ai~="" then stealAvatar(ai) end end})
av:CreateSection("Fake Skins")
av:CreateToggle({Name="Fake Korblox (Direita)",CurrentValue=false,Callback=function(v) S.KorbloxOn=v fakeKorblox(v) end})
av:CreateToggle({Name="Fake Headless",CurrentValue=false,Callback=function(v) S.HeadlessOn=v fakeHeadless(v) end})
print("[Neymar Hub] FULL carregado — TPS")
