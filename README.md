local UserInputService = game:GetService("UserInputService")

local ativo = false
local nomeHighlight = "KimiRedHighlight"
local highlights = {}

local function limparHighlights()
	for _, highlight in ipairs(highlights) do
		highlight:Destroy()
	end
	table.clear(highlights)
end

local function aplicarHighlights()
	limparHighlights()

	if not ativo then
		return
	end

	for _, objeto in ipairs(workspace:GetDescendants()) do
		if objeto:IsA("Humanoid") and objeto.Parent and objeto.Parent:IsA("Model") then
			local personagem = objeto.Parent
			local highlight = personagem:FindFirstChild(nomeHighlight)

			if not highlight then
				highlight = Instance.new("Highlight")
				highlight.Name = nomeHighlight
				highlight.FillColor = Color3.fromRGB(255, 0, 0)   -- vermelho
				highlight.OutlineColor = Color3.fromRGB(120, 0, 0)
				highlight.FillTransparency = 0.55
				highlight.OutlineTransparency = 0
				highlight.Parent = personagem
			end

			table.insert(highlights, highlight)
		end
	end
end

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then
		return
	end

	if input.KeyCode == Enum.KeyCode.F then
		ativo = not ativo
		aplicarHighlights()
	end
end)

workspace.DescendantAdded:Connect(function(desc)
	if ativo and desc:IsA("Humanoid") then
		task.defer(aplicarHighlights)
	end
end)

workspace.DescendantRemoving:Connect(function(desc)
	if desc:IsA("Humanoid") then
		task.defer(aplicarHighlights)
	end
end)
