<template>
	<div class="report-config">
		<!-- 页面顶部操作栏 -->
		<div class="top-action-bar">
			<h3>报表配置</h3>
			<div class="action-buttons">
				<el-button @click="toggleFullScreen">
					<el-icon v-if="!isFullScreen"><FullScreen /></el-icon>
					<el-icon v-else><Close /></el-icon>
					{{ isFullScreen ? '退出全屏' : '全屏' }}
				</el-button>
				<el-button type="primary" @click="handleSave">
					<el-icon><Check /></el-icon>
					保存报表
				</el-button>
			</div>
		</div>

		<!-- 主内容区域 -->
		<div class="main-content">
			<!-- 左侧数据集字段选择区域 -->
			<div class="left-panel">
				<div class="dataset-selector-wrapper">
					<h3>数据集选择</h3>
					<el-button @click="showDatasetDialog = true" class="select-dataset-btn">
						<el-icon><List /></el-icon>
						选择数据集
					</el-button>
					<div v-if="selectedDatasetNames.length > 0" class="selected-datasets-display">
						<div class="selected-datasets-label">已选数据集：</div>
						<div class="selected-datasets-list">
							<el-tag
								v-for="name in selectedDatasetNames"
								:key="name"
								type="success"
								effect="plain"
								class="dataset-tag"
							>
								{{ name }}
							</el-tag>
						</div>
					</div>
				</div>

				<h3>数据集字段</h3>
				<div class="field-list">
					<div
						v-for="field in datasetFields"
						:key="field.id"
						class="field-item"
						:class="{ 'field-used': isFieldUsed(field.id) }"
						draggable="true"
						@dragstart="handleDragStart($event, field)"
					>
						<div class="field-name-row">
							<el-icon><List /></el-icon>
							<span :title="field.label">{{ field.label }}</span>
						</div>
						<span class="field-type" :title="field.type">({{ field.type }})</span>
					</div>
				</div>
			</div>
			<!-- 右侧内容区域（中间+下方） -->
			<div class="right-content">
				<!-- 报表配置模块 -->
				<div class="report-config-panel">
					<div class="panel-header">
						<h3>报表配置</h3>
					</div>
					<div class="config-form">
						<el-form :model="reportConfig" label-width="100px">
							<el-row :gutter="20">
								<el-col :span="8">
									<el-form-item label="报表名称">
										<el-input v-model="reportConfig.name" placeholder="请输入报表名称" />
									</el-form-item>
								</el-col>
								<el-col :span="8">
									<el-form-item label="报表编号">
										<el-input v-model="reportConfig.code" placeholder="请输入报表编号" />
									</el-form-item>
								</el-col>
								<el-col :span="8">
									<el-form-item label="是否初始查询">
										<el-select v-model="reportConfig.type" placeholder="请选择">
											<el-option label="是" value="1" />
											<el-option label="否" value="2" />
										</el-select>
									</el-form-item>
								</el-col>
							</el-row>
							<el-row :gutter="20">
								<el-col :span="8">
									<el-form-item label="是否展示口径">
										<el-select v-model="reportConfig.type" placeholder="请选择">
											<el-option label="是" value="1" />
											<el-option label="否" value="2" />
										</el-select>
									</el-form-item>
								</el-col>
								<el-col :span="8">
									<el-form-item label="查询条件默认展开">
										<el-select v-model="reportConfig.type" placeholder="请选择">
											<el-option label="是" value="1" />
											<el-option label="否" value="2" />
										</el-select>
									</el-form-item>
								</el-col>
							</el-row>
							<el-row>
								<el-col :span="24">
									<el-form-item label="报表描述">
										<el-input v-model="reportConfig.description" type="textarea" :rows="3" placeholder="请输入报表描述" />
									</el-form-item>
								</el-col>
							</el-row>
						</el-form>
					</div>
				</div>
        			<!-- 中间报表表头拖拽展示生成区域 -->
				<div class="center-panel">
					<div class="center-panel-header">
						<h3>报表表头</h3>
						<div class="header-actions">
							<el-button :type="showPreview ? 'warning' : 'success'" @click="togglePreview" :disabled="reportHeaders.length === 0">
								<el-icon><View /></el-icon>
								{{ showPreview ? '关闭预览' : '数据预览' }}
							</el-button>
							<el-button type="primary" @click="createHeaderContainer">
								<el-icon><Plus /></el-icon>
								创建表头容器
							</el-button>
						</div>
					</div>
					<el-divider />
					<div v-if="queryFields.length > 0" class="query-fields-bar">
						<div class="query-bar-title">
							<el-icon><Search /></el-icon>
							<span>查询条件</span>
						</div>
						<div class="query-bar-content">
							<div
								v-for="field in queryFields"
								:key="field.id"
								class="query-condition-item"
								@click="openQueryFieldConfig(field)"
							>
								<div class="query-condition-label">{{ field.label }}</div>
								<div class="query-condition-value">
									<el-input
										v-model="field.defaultValue"
										:placeholder="getQueryPlaceholder(field)"
										readonly
										size="small"
									>
										<template #suffix>
											<el-icon class="query-icon"><Setting /></el-icon>
										</template>
									</el-input>
								</div>
							</div>
						</div>
					</div>
					<div class="report-header" @dragover.prevent="handleDragOver" @dragleave="handleDragLeave" @drop="handleDrop">
						<table v-if="reportHeaders.length > 0" class="header-table">
							<thead>
								<tr v-for="(row, index) in generateHeaderRows()" :key="index" class="header-row">
									<td
													v-for="(cell, cellIndex) in row"
													:key="cellIndex"
													:colspan="cell.colspan"
													:rowspan="cell.rowspan"
													:class="[
														'header-cell',
														{
															selected: selectedHeaderField === cell.field,
															'is-container': cell.field.isContainer,
															'highlight-left': currentDropTarget.field === cell.field && currentDropTarget.position === 'left',
															'highlight-right': currentDropTarget.field === cell.field && currentDropTarget.position === 'right',
															'highlight-bottom': currentDropTarget.field === cell.field && currentDropTarget.position === 'bottom'
														}
													]"
													:style="{
														minWidth: cell.field.width + 'px'
													}"
												>
													<HeaderFieldItem
														:field="cell.field"
														:parent-field="cell.parentField"
														@drag-start="handleHeaderDragStart"
														@drop="handleFieldDrop"
														@select-field="selectHeaderField"
														@remove-field="removeHeaderField"
														@drag-over="handleHeaderItemDragOver"
														@drag-leave="handleHeaderItemDragLeave"
													/>
												</td>
								</tr>
							</thead>
							<tbody v-if="showPreview && previewDataList.length > 0">
										<tr v-for="(data, rowIndex) in previewDataList" :key="rowIndex" class="preview-data-row">
											<td
												v-for="field in leafFields"
												:key="field.id"
												:style="{
													textAlign: field.align,
													minWidth: field.width + 'px'
												}"
												class="preview-data-cell"
											>
												{{ data[field.id] }}
											</td>
										</tr>
									</tbody>
									<tbody v-else-if="showPreview">
										<tr class="preview-empty-row">
											<td :colspan="leafFields.length" class="preview-empty-cell">
												暂无数据
											</td>
										</tr>
									</tbody>
						</table>
						<div class="drop-area" v-if="reportHeaders.length === 0">
							<el-icon class="drop-icon"><Plus /></el-icon>
							<span>拖拽字段到此处生成报表表头</span>
						</div>
					</div>
				</div>


			</div>
		</div>
		<!-- 数据集选择弹窗 -->
		<el-dialog v-model="showDatasetDialog" title="选择数据集" width="500px">
			<el-checkbox-group v-model="selectedDatasets">
				<el-checkbox v-for="dataset in datasets" :key="dataset.id" :label="dataset.id" :value="dataset.id">
					{{ dataset.name }}
				</el-checkbox>
			</el-checkbox-group>
			<template #footer>
				<el-button @click="showDatasetDialog = false">取消</el-button>
				<el-button type="primary" @click="confirmDatasetSelection">确定</el-button>
			</template>
		</el-dialog>

		<!-- 右侧字段属性配置抽屉 -->
		<el-drawer v-model="showPropertyDrawer" title="字段属性配置" direction="rtl" size="400px">
			<template #header>
				<div class="drawer-header">
					<span>字段属性配置</span>
					<el-button v-if="selectedHeaderField && selectedHeaderField.isContainer" type="primary" size="small" @click="createChildHeader">
						<el-icon><Plus /></el-icon>
						创建下级表头
					</el-button>
				</div>
			</template>
			<div v-if="selectedHeaderField" class="property-form">
				<el-form :model="selectedHeaderField" label-width="80px">
					<div class="config-section">
						<div class="section-title">展示字段信息配置</div>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="字段名称">
									<el-input v-model="selectedHeaderField.label" />
								</el-form-item>
							</el-col>
						</el-row>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="字段类型">
									<el-select v-model="selectedHeaderField.type" disabled style="width: 100%">
										<el-option label="字符串" value="string" />
										<el-option label="数字" value="number" />
										<el-option label="日期" value="date" />
									</el-select>
								</el-form-item>
							</el-col>
						</el-row>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="对齐方式">
									<el-select v-model="selectedHeaderField.align" style="width: 100%">
										<el-option label="左对齐" value="left" />
										<el-option label="居中" value="center" />
										<el-option label="右对齐" value="right" />
									</el-select>
								</el-form-item>
							</el-col>
						</el-row>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="宽度">
									<el-input-number v-model="selectedHeaderField.width" :min="50" :max="500" :step="10" style="width: 100%" />
								</el-form-item>
							</el-col>
						</el-row>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="是否显示">
									<el-switch v-model="selectedHeaderField.visible" />
								</el-form-item>
							</el-col>
						</el-row>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="排序方式">
									<el-select v-model="selectedHeaderField.sort" style="width: 100%">
										<el-option label="不排序" value="none" />
										<el-option label="升序" value="asc" />
										<el-option label="降序" value="desc" />
									</el-select>
								</el-form-item>
							</el-col>
						</el-row>
					</div>

					<div class="config-section">
						<div class="section-title">查询字段信息配置</div>
						<el-row :gutter="20">
							<el-col :span="24">
								<el-form-item label="是否查询字段">
									<el-switch v-model="selectedHeaderField.isQueryField" />
								</el-form-item>
							</el-col>
						</el-row>
						<el-row v-if="selectedHeaderField.isQueryField" :gutter="20">
							<el-col :span="24">
								<el-form-item label="查询类型">
									<el-select v-model="selectedHeaderField.queryType" style="width: 100%">
										<el-option label="等于" value="eq" />
										<el-option label="包含" value="like" />
										<el-option label="大于" value="gt" />
										<el-option label="小于" value="lt" />
										<el-option label="范围" value="range" />
									</el-select>
								</el-form-item>
							</el-col>
						</el-row>
						<el-row v-if="selectedHeaderField.isQueryField" :gutter="20">
							<el-col :span="24">
								<el-form-item label="默认值">
									<el-input v-model="selectedHeaderField.defaultValue" placeholder="请输入默认值" />
								</el-form-item>
							</el-col>
						</el-row>
					</div>
				</el-form>
			</div>
			<div v-else class="no-selection">
				<el-empty description="请选择一个报表字段进行配置" />
			</div>
		</el-drawer>
	</div>
</template>
<script setup>
import { ref, reactive, computed } from "vue";
import { List, Document, Delete, Plus, Check, View, Search, Setting, FullScreen, Close } from "@element-plus/icons-vue";
import HeaderFieldItem from "./HeaderFieldItem.vue";
import { ElMessage } from "element-plus";

const reportConfig = reactive({
	name: "",
	code: "",
	type: "1",
	status: "draft",
	description: ""
});

const datasets = reactive([
	{
		id: "dataset1",
		name: "员工信息",
		fields: [
			{ id: "field1", label: "姓名", type: "string" },
			{ id: "field2", label: "年龄", type: "number" },
			{ id: "field3", label: "性别", type: "string" },
			{ id: "field4", label: "部门", type: "string" },
			{ id: "field1", label: "姓名", type: "string" },
			{ id: "field2", label: "年龄", type: "number" },
			{ id: "field3", label: "性别", type: "string" },
			{ id: "field4", label: "部门", type: "string" },
			{ id: "field1", label: "姓名", type: "string" },
			{ id: "field2", label: "年龄", type: "number" },
			{ id: "field3", label: "性别", type: "string" },
			{ id: "field4", label: "部门", type: "string" },
			{ id: "field1", label: "姓名", type: "string" },
			{ id: "field2", label: "年龄", type: "number" },
			{ id: "field3", label: "性别", type: "string" },
			{ id: "field4", label: "部门", type: "string" }
		]
	},
	{
		id: "dataset2",
		name: "薪资信息",
		fields: [
			{ id: "field5", label: "入职日期入职日期入职日期入职日期入职日期入职日期", type: "date" },
			{ id: "field6", label: "工资", type: "number" },
			{ id: "field7", label: "绩效", type: "number" }
		]
	},
	{
		id: "dataset3",
		name: "联系方式",
		fields: [
			{ id: "field8", label: "邮箱", type: "string" },
			{ id: "field9", label: "电话", type: "string" },
			{ id: "field10", label: "地址", type: "string" }
		]
	}
]);

const selectedDatasets = ref([]);
const showDatasetDialog = ref(false);

const confirmDatasetSelection = () => {
	showDatasetDialog.value = false;
};

const datasetFields = computed(() => {
	if (selectedDatasets.value.length === 0) {
		return [];
	}
	const fields = [];
	selectedDatasets.value.forEach(datasetId => {
		const dataset = datasets.find(d => d.id === datasetId);
		if (dataset) {
			fields.push(...dataset.fields);
		}
	});
	return fields;
});

const selectedDatasetNames = computed(() => {
	if (selectedDatasets.value.length === 0) {
		return [];
	}
	return selectedDatasets.value.map(datasetId => {
		const dataset = datasets.find(d => d.id === datasetId);
		return dataset ? dataset.name : '';
	}).filter(name => name);
});

const reportHeaders = reactive([]);
const selectedHeaderField = ref(null);
const isDraggingOver = ref(false);
const currentDragData = ref(null);
const dragPreview = ref(null);
const currentDropTarget = ref({
	field: null,
	position: null
});

const showPreview = ref(false);
const previewDataList = ref([]);
const showPropertyDrawer = ref(false);
const isFullScreen = ref(false);

const leafFields = computed(() => {
	const leaves = [];
	const collectLeaves = (fields) => {
		fields.forEach(field => {
			if (!field.children || field.children.length === 0) {
				leaves.push(field);
			} else {
				collectLeaves(field.children);
			}
		});
	};
	collectLeaves(reportHeaders);
	return leaves;
});

const queryFields = computed(() => {
	const queryFieldList = [];
	const collectQueryFields = (fields) => {
		fields.forEach(field => {
			if (field.isQueryField) {
				queryFieldList.push(field);
			}
			if (field.children && field.children.length > 0) {
				collectQueryFields(field.children);
			}
		});
	};
	collectQueryFields(reportHeaders);
	return queryFieldList;
});

const usedFieldIds = computed(() => {
	const ids = [];
	const collectIds = (fields) => {
		fields.forEach(field => {
			if (field.id && !field.isContainer) {
				ids.push(field.id);
			}
			if (field.children && field.children.length > 0) {
				collectIds(field.children);
			}
		});
	};
	collectIds(reportHeaders);
	return ids;
});

const isFieldUsed = (fieldId) => {
	return usedFieldIds.value.includes(fieldId);
};

const handleDragStart = (event, field) => {
	event.dataTransfer.setData("type", "field");
	event.dataTransfer.setData("data", JSON.stringify(field));
	currentDragData.value = {
		type: "field",
		field: field
	};
	console.log("Drag start:", currentDragData.value);
};

const handleDragOver = event => {
	isDraggingOver.value = true;

	if (!currentDragData.value) {
		return;
	}

	const { type, field } = currentDragData.value;

	if (event.target === event.currentTarget) {
		const reportHeader = event.currentTarget;
		const rect = reportHeader.getBoundingClientRect();
		const x = event.clientX - rect.left;
		const width = rect.width;
		const y = event.clientY - rect.top;
		const height = rect.height;

		let position = "center";
		if (x < width * 0.3) {
			position = "left";
		} else if (x > width * 0.7) {
			position = "right";
		} else if (y > height * 0.7) {
			position = "bottom";
		}

		dragPreview.value = {
			field: field,
			position: position
		};
	} else {
		dragPreview.value = null;
	}
};

const handleDragLeave = () => {
	isDraggingOver.value = false;
	dragPreview.value = null;
};

const handleHeaderDragStart = (event, headerField, parentField = null) => {
	event.dataTransfer.setData("type", "headerTree");
	event.dataTransfer.setData("data", JSON.stringify({ id: headerField.id }));

	currentDragData.value = {
		type: "headerTree",
		field: headerField,
		parent: parentField
	};
};

const findNodeInfo = (nodes, target, parent = null) => {
	for (let i = 0; i < nodes.length; i++) {
		const node = nodes[i];
		if (node === target) {
			return { parent, index: i, siblings: nodes };
		}
		if (node.children?.length) {
			const res = findNodeInfo(node.children, target, node);
			if (res) return res;
		}
	}
	return null;
};

const isDescendant = (parent, child) => {
	if (!parent.children || parent.children.length === 0) {
		return false;
	}
	for (const node of parent.children) {
		if (node === child) {
			return true;
		}
		if (isDescendant(node, child)) {
			return true;
		}
	}
	return false;
};

const moveHeaderTree = (source, target, position) => {
		const sourceInfo = findNodeInfo(reportHeaders, source);
		const targetInfo = findNodeInfo(reportHeaders, target);

		if (!sourceInfo || !targetInfo) return;

		// 🚫 不允许将父节点拖拽到其子节点下（防止循环引用）
		if (isDescendant(source, target)) {
			ElMessage.warning('不能将父级表头拖拽到其子级表头下');
			return;
		}

		// 1️⃣ 从原位置删除整棵节点
		sourceInfo.siblings.splice(sourceInfo.index, 1);

		// 2️⃣ 重新计算插入位置
		let insertIndex = targetInfo.index;
		if (position === "right") insertIndex += 1;

		// 修正索引（源节点在目标前面）
		if (sourceInfo.index < targetInfo.index && sourceInfo.parent === targetInfo.parent) {
			insertIndex -= 1;
		}

		// 3️⃣ 插入整棵节点（children 自动跟随）
		if (position === "bottom") {
			// 拖放到目标字段下方（作为子节点）
			if (!target.children) {
				target.children = [];
			}
			target.children.push(source);
		} else {
			// 拖放到目标字段左侧或右侧（作为同级节点）
			targetInfo.siblings.splice(insertIndex, 0, source);
		}
	};
const processDrop = (event, targetField = null) => {
	event.preventDefault();
	const type = event.dataTransfer.getData("type");
	const data = JSON.parse(event.dataTransfer.getData("data"));

	console.log("Drop event type:", type);
	console.log("Drop data:", data);
	console.log("Target field:", targetField);
	console.log("Current drop target:", currentDropTarget.value);
	console.log("Before reportHeaders:", reportHeaders);

	let dropField = null;
	let dropPosition = null;

	if (currentDropTarget.value.field && currentDropTarget.value.position) {
		dropField = currentDropTarget.value.field;
		dropPosition = currentDropTarget.value.position;
	} else if (targetField) {
		dropField = targetField;
		dropPosition = "bottom";
	}

	if (type === "field") {
				const newField = JSON.parse(JSON.stringify(data));
				newField.align = "left";
				// 根据表头字符数计算默认宽度，每个字符25px，无字符时100px
				const labelLength = newField.label ? newField.label.length : 0;
				newField.width = labelLength > 0 ? labelLength * 25 : 100;
				newField.visible = true;
				newField.sort = "none";
				newField.isQueryField = false;
				newField.queryType = "eq";
				newField.defaultValue = "";
				newField.children = [];

		if (dropField && dropPosition) {
			if (dropPosition === "bottom") {
				if (dropField.isContainer) {
					dropField.children.push(newField);
				}
			} else if (dropPosition === "left" || dropPosition === "right") {
				const targetInfo = findNodeInfo(reportHeaders, dropField);
				if (targetInfo) {
					const index = targetInfo.index;
					if (dropPosition === "left") {
						targetInfo.siblings.splice(index, 0, newField);
					} else {
						targetInfo.siblings.splice(index + 1, 0, newField);
					}
				}
			}
		} else {
			if (dragPreview.value && dragPreview.value.position === "left") {
				reportHeaders.unshift(newField);
			} else if (dragPreview.value && dragPreview.value.position === "right") {
				reportHeaders.push(newField);
			} else {
				reportHeaders.push(newField);
			}
		}
	} else if (type === "headerTree") {
		// 检查是否将字段表头或容器拖拽到字段表头下
		if (currentDropTarget.value.position === "bottom" && currentDropTarget.value.field && !currentDropTarget.value.field.isContainer) {
			// 不能拖拽到字段表头下，只能拖拽到表头容器下
			ElMessage.warning('只能将表头拖拽到表头容器下，不能拖拽到字段表头下');
			return;
		}
		moveHeaderTree(currentDragData.value.field, currentDropTarget.value.field, currentDropTarget.value.position);
	}

	currentDropTarget.value = {
		field: null,
		position: null
	};

	console.log("After reportHeaders:", reportHeaders);
};

const handleDrop = event => {
	processDrop(event);
	isDraggingOver.value = false;
	dragPreview.value = null;
	currentDragData.value = null;
};

const handleFieldDrop = (event, targetField) => {
	processDrop(event, targetField);
	isDraggingOver.value = false;
	dragPreview.value = null;
	currentDragData.value = null;
};

const removeHeaderField = (headerField, parentField = null) => {
	if (selectedHeaderField.value === headerField) {
		selectedHeaderField.value = null;
	}

	const fields = parentField ? parentField.children : reportHeaders;
	const index = fields.indexOf(headerField);
	if (index > -1) {
		fields.splice(index, 1);
	}
};

const createHeaderContainer = () => {
		const label = `表头容器_${reportHeaders.length + 1}`;
		// 根据容器名称字符数计算默认宽度，每个字符25px，无字符时100px
		const labelLength = label ? label.length : 0;
		const width = labelLength > 0 ? labelLength * 25 : 100;
		const newContainer = {
			id: `container_${Date.now()}`,
			label: label,
			align: "left",
			width: width,
			visible: true,
			sort: "none",
			isQueryField: false,
			queryType: "eq",
			defaultValue: "",
			children: [],
			isContainer: true
		};
		reportHeaders.push(newContainer);
	};

const createChildHeader = () => {
	if (!selectedHeaderField.value) return;

	// 确保children数组存在
	if (!selectedHeaderField.value.children) {
		selectedHeaderField.value.children = [];
	}

	// 创建新的子表头容器
		const label = `子表头_${selectedHeaderField.value.children.length + 1}`;
		// 根据子表头名称字符数计算默认宽度，每个字符25px，无字符时100px
		const labelLength = label ? label.length : 0;
		const width = labelLength > 0 ? labelLength * 25 : 100;
		const childField = {
			id: `container_${Date.now()}`,
			label: label,
			type: "string",
			align: "left",
			width: width,
			visible: true,
			sort: "none",
			isQueryField: false,
			queryType: "eq",
			defaultValue: "",
			children: [],
			isContainer: true
		};

	// 将子表头添加到选中字段的children中
	selectedHeaderField.value.children.push(childField);
	selectedHeaderField.value.isContainer = true;

	console.log("---", selectedHeaderField.value);
};

const selectHeaderField = field => {
	console.log("---", field);
	selectedHeaderField.value = field;
	showPropertyDrawer.value = true;
	console.log("----++", selectedHeaderField.value);
};

const openQueryFieldConfig = field => {
	selectedHeaderField.value = field;
	showPropertyDrawer.value = true;
};

const getQueryPlaceholder = field => {
	const typeMap = {
		eq: `请输入${field.label}`,
		like: `请输入${field.label}（支持模糊查询）`,
		gt: `请输入大于${field.label}的值`,
		lt: `请输入小于${field.label}的值`,
		range: `请选择${field.label}范围`
	};
	return typeMap[field.queryType] || `请输入${field.label}`;
};

const togglePreview = () => {
		if (showPreview.value) {
			showPreview.value = false;
			return;
		}

		if (leafFields.value.length === 0) {
			ElMessage.warning("请先添加报表表头字段");
			return;
		}

		const mockData = [];
		for (let i = 1; i <= 10; i++) {
			const rowData = {};
			leafFields.value.forEach(field => {
				if (field.type === "string") {
					rowData[field.id] = `${field.label}_${i}`;
				} else if (field.type === "number") {
					rowData[field.id] = Math.floor(Math.random() * 1000);
				} else if (field.type === "date") {
					const date = new Date();
					date.setDate(date.getDate() - Math.floor(Math.random() * 30));
					rowData[field.id] = date.toISOString().split("T")[0];
				} else {
					rowData[field.id] = `数据_${i}`;
				}
			});
			mockData.push(rowData);
		}

		previewDataList.value = mockData;
		showPreview.value = true;
	};

	const toggleFullScreen = () => {
		const element = document.documentElement;
		if (!isFullScreen.value) {
			// 进入全屏
			if (element.requestFullscreen) {
				element.requestFullscreen();
			} else if (element.mozRequestFullScreen) {
				element.mozRequestFullScreen();
			} else if (element.webkitRequestFullscreen) {
				element.webkitRequestFullscreen();
			} else if (element.msRequestFullscreen) {
				element.msRequestFullscreen();
			}
			isFullScreen.value = true;
		} else {
			// 退出全屏
			if (document.exitFullscreen) {
				document.exitFullscreen();
			} else if (document.mozCancelFullScreen) {
				document.mozCancelFullScreen();
			} else if (document.webkitExitFullscreen) {
				document.webkitExitFullscreen();
			} else if (document.msExitFullscreen) {
				document.msExitFullscreen();
			}
			isFullScreen.value = false;
		}
	};

	// 监听全屏状态变化
	document.addEventListener('fullscreenchange', () => {
		isFullScreen.value = !!document.fullscreenElement;
	});
	document.addEventListener('mozfullscreenchange', () => {
		isFullScreen.value = !!document.mozFullScreenElement;
	});
	document.addEventListener('webkitfullscreenchange', () => {
		isFullScreen.value = !!document.webkitFullscreenElement;
	});
	document.addEventListener('msfullscreenchange', () => {
		isFullScreen.value = !!document.msFullscreenElement;
	});

const handleHeaderItemDragOver = (event, field, position) => {
	event.preventDefault();
	event.stopPropagation();

	if (position) {
		currentDropTarget.value = {
			field: field,
			position: position
		};

		isDraggingOver.value = false;
	} else {
		currentDropTarget.value = {
			field: null,
			position: null
		};
	}
};

const handleHeaderItemDragLeave = field => {
	currentDropTarget.value = {
		field: null,
		position: null
	};
};
const getMaxDepth = field => {
	if (!field.children || field.children.length === 0) {
		return 1;
	}
	return 1 + Math.max(...field.children.map(child => getMaxDepth(child)));
};

const shouldRenderChildren = field => {
	if (!field.children || field.children.length === 0) {
		return false;
	}
	return true;
};

const getEffectiveDepth = field => {
	if (!shouldRenderChildren(field)) {
		return 1;
	}
	if (!field.children || field.children.length === 0) {
		return 1;
	}
	const childDepths = field.children.map(child => getEffectiveDepth(child));
	if (childDepths.length === 0) {
		return 1;
	}
	const maxChildDepth = Math.max(...childDepths);
	return 1 + maxChildDepth;
};

const getLeafCount = field => {
	if (!field.children || field.children.length === 0) {
		return 1;
	}
	return field.children.reduce((sum, child) => sum + getLeafCount(child), 0);
};

const generateHeaderRows = () => {
	if (!reportHeaders.length) return [];

	const maxDepth = Math.max(...reportHeaders.map(getMaxDepth));
	const rows = Array.from({ length: maxDepth }, () => []);

	const buildHeaderRows = (field, level, parentField = null) => {
		const leafCount = getLeafCount(field);
		const rowspan = field.children?.length ? 1 : maxDepth - level + 1;

		rows[level].push({
			field,
			colspan: leafCount,
			rowspan,
			parentField
		});

		if (field.children && field.children.length) {
			field.children.forEach(child => {
				buildHeaderRows(child, level + 1, field);
			});
		}
	};

	reportHeaders.forEach(field => {
		buildHeaderRows(field, 0);
	});

	return rows;
};

const handleSave = () => {
	if (!reportConfig.name) {
		ElMessage.warning("请输入报表名称");
		return;
	}

	if (!reportConfig.code) {
		ElMessage.warning("请输入报表编码");
		return;
	}

	if (reportHeaders.length === 0) {
		ElMessage.warning("请至少添加一个报表表头");
		return;
	}

	const saveData = {
		reportConfig: {
			...reportConfig,
			createdAt: new Date().toISOString(),
			updatedAt: new Date().toISOString()
		},
		headers: JSON.parse(JSON.stringify(reportHeaders)),
		datasets: selectedDatasets.value
	};

	console.log("保存的报表配置数据:", saveData);
	ElMessage.success("报表配置保存成功！");

	return saveData;
};
</script>
<style scoped lang="scss">
.report-config {
	display: flex;
	flex-direction: column;
	gap: 10px;
	background-color: #f5f7fa;
	height: 100%;

	/* 页面顶部操作栏 */
	.top-action-bar {
		display: flex;
		justify-content: space-between;
		align-items: center;
		background-color: #fff;
		padding: 0 30px;
		// box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
		height: 50px;
		border-bottom: 1px solid #dcdfe6;

		h2 {
			margin: 0;
			color: #303133;
			font-size: 24px;
			font-weight: 600;
		}

		h3 {
			margin: 0;
			color: #303133;
			font-size: 18px;
			font-weight: 600;
		}

		.action-buttons {
			display: flex;
			gap: 10px;
		}

		.el-button {
			padding: 12px 20px;
			font-size: 14px;

			.el-icon {
				margin-right: 8px;
			}
		}
	}

	/* 主内容区域 */
	.main-content {
		display: flex;
		gap: 10px;
		height: calc(100% - 50px);
		overflow-y: auto;

		/* 左侧面板 */
		.left-panel {
			width: 250px;
			// min-width: 300px;
			background-color: #fff;
			box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
			padding: 0 20px;
			flex-shrink: 0;
			height: 100%;
			overflow: auto;

			h3 {
				margin-bottom: 20px;
				color: #303133;
			}

			.dataset-selector-wrapper {
				margin-bottom: 20px;
			}

			.select-dataset-btn {
				width: 100%;
				justify-content: flex-start;

				.el-icon {
					margin-right: 8px;
				}
			}

			.selected-datasets-display {
				margin-top: 15px;
				padding: 12px;
				background-color: #f5f7fa;
				border-radius: 4px;
				border: 1px solid #e4e7ed;

				.selected-datasets-label {
					font-size: 14px;
					color: #606266;
					margin-bottom: 8px;
					font-weight: 500;
				}

				.selected-datasets-list {
					display: flex;
					flex-wrap: wrap;
					gap: 8px;

					.dataset-tag {
						font-size: 13px;
						max-width: 100%;
						word-wrap: break-word;
						word-break: break-all;
						white-space: normal;
						line-height: 1.5;
						padding: 4px 10px;
					}
				}
			}

			.field-list {
				display: flex;
				flex-wrap: wrap;
				gap: 10px;

				.field-item {
					display: inline-flex;
					flex-direction: column;
					gap: 4px;
					padding: 8px 10px;
					background-color: #ecf5ff;
					border: 1px solid #d9ecff;
					border-radius: 4px;
					cursor: move;
					transition: all 0.3s;
					// min-width: 120px;
					max-width: 200px;

					&:hover {
						background-color: #d9ecff;
						border-color: #91d5ff;
						transform: translateY(-2px);
						box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
					}

					&.field-used {
						background-color: #e1f3d8;
						border-color: #c2e7b0;
						position: relative;

						&::after {
							content: '✓';
							position: absolute;
							top: 2px;
							right: 4px;
							font-size: 12px;
							color: #67c23a;
							font-weight: bold;
						}

						&:hover {
							background-color: #d4e8c8;
							border-color: #b3d99a;
						}
					}

					.field-name-row {
						display: flex;
						align-items: center;
						gap: 6px;
						overflow: hidden;
						width: 100%;

						span {
							flex: 1;
							overflow: hidden;
							text-overflow: ellipsis;
							white-space: nowrap;
						}
					}

					.field-type {
						font-size: 12px;
						color: #909399;
						overflow: hidden;
						text-overflow: ellipsis;
						white-space: nowrap;
						width: 100%;
					}
				}
			}
		}

		/* 右侧内容区域 */
		.right-content {
			display: flex;
			flex-direction: column;
			gap: 10px;
			flex: 1;
			height: 100%;
			overflow: auto;
		}
	}

	/* 报表配置面板 */
	.report-config-panel {
		background-color: #fff;
		box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
		padding: 10px;
		.panel-header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			margin-bottom: 20px;

			h3 {
				margin: 0;
				color: #303133;
			}
		}

		.config-form {
			.el-form {
				margin: 0;
			}
		}
	}
  /* 中间面板 */
	.center-panel {
		background-color: #fff;
		box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
		padding: 10px;
    flex: 1;
		.center-panel-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 20px;

		h3 {
			margin: 0;
			color: #303133;
		}

		.header-actions {
			display: flex;
			gap: 10px;
		}
	}

		.query-fields-bar {
			display: flex;
			flex-direction: column;
			gap: 12px;
			padding: 16px;
			background-color: #f8f9fa;
			border: 1px solid #e4e7ed;
			border-radius: 4px;
			margin-bottom: 16px;

			.query-bar-title {
				display: flex;
				align-items: center;
				gap: 8px;
				font-size: 14px;
				font-weight: 600;
				color: #303133;
				padding-bottom: 12px;
				border-bottom: 1px solid #e4e7ed;

				.el-icon {
					color: #409eff;
					font-size: 16px;
				}
			}

			.query-bar-content {
				display: flex;
				flex-wrap: wrap;
				gap: 16px;

				.query-condition-item {
					display: flex;
					align-items: center;
					gap: 8px;
					cursor: pointer;
					transition: all 0.3s;

					&:hover {
						.query-condition-label {
							color: #409eff;
						}

						.query-condition-value {
							.el-input {
								:deep(.el-input__wrapper) {
									border-color: #409eff;
									box-shadow: 0 0 0 1px #409eff inset;
								}
							}
						}
					}

					.query-condition-label {
						font-size: 14px;
						color: #606266;
						white-space: nowrap;
						transition: color 0.3s;
					}

					.query-condition-value {
						.el-input {
							width: 200px;

							:deep(.el-input__wrapper) {
								background-color: #fff;
								cursor: pointer;
								transition: all 0.3s;

								&:hover {
									background-color: #f5f7fa;
								}
							}

							.query-icon {
								color: #909399;
								font-size: 14px;
							}
						}
					}
				}
			}
		}

		.report-header {
			position: relative;
			min-height: 80px;
			padding: 10px;
			border: 1px solid #ebeef5;
			border-radius: 4px;
			// overflow: auto;

			.header-table {
				width: 100%;
				border-collapse: collapse;
				border: 1px solid #ebeef5;

				.header-row {
					background-color: #fafafa;
				}

				.header-cell {
						position: relative;
						min-width: 120px;
						min-height: 48px;
						height: 100%;
						padding: 0;
						border: 1px solid #ebeef5;
						text-align: center;
						vertical-align: middle;
						cursor: pointer;
						transition: all 0.3s;

					&:hover {
						background-color: #ecf5ff;
						border-color: #d6e4ff;
					}

					&.selected {
						background-color: #ecf5ff;
						border-color: #409eff;
						box-shadow: inset 0 0 0 2px #409eff;
					}

					&.is-container {
						background-color: #f9f0ff;
						border-color: #e9d5ff;
					}

					&.highlight-left {
						border-left: 6px solid #409eff;
						box-shadow: -3px 0 10px rgba(64, 158, 255, 0.3);
						animation: pulse 1.5s infinite;
					}

					&.highlight-right {
						border-right: 6px solid #409eff;
						box-shadow: 3px 0 10px rgba(64, 158, 255, 0.3);
						animation: pulse 1.5s infinite;
					}

					&.highlight-bottom {
						border-bottom: 6px solid #409eff;
						box-shadow: 0 3px 10px rgba(64, 158, 255, 0.3);
						animation: pulse 1.5s infinite;
					}
				}
			}

			.drop-area {
				display: flex;
				flex-direction: column;
				align-items: center;
				justify-content: center;
				gap: 10px;
				min-height: 100px;
				font-size: 16px;
				color: #909399;
				border: 2px dashed #d9d9d9;
				border-radius: 4px;

				&:hover {
					background-color: #fafafa;
					border-color: #91d5ff;
				}

				.drop-icon {
					font-size: 48px;
					color: #c0c4cc;
				}
			}

			.preview-data-row {
										&:hover {
											background-color: #f5f7fa;
										}

										.preview-data-cell {
											padding: 12px 8px;
											border: 1px solid #ebeef5;
											color: #606266;
										}
									}

									.preview-empty-row {
										.preview-empty-cell {
											padding: 40px 0;
											border: 1px solid #ebeef5;
											text-align: center;
											color: #909399;
											font-size: 14px;
										}
									}
		}
	}

	.drawer-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		width: 100%;

		.el-button {
			margin-left: 10px;
		}
	}

	.property-form {
		padding: 10px;

		.config-section {
			margin-bottom: 24px;
			padding: 16px;
			background-color: #f5f7fa;
			border-radius: 4px;

			&:last-child {
				margin-bottom: 0;
			}

			.section-title {
				font-size: 14px;
				font-weight: 600;
				color: #303133;
				margin-bottom: 16px;
				padding-bottom: 8px;
				border-bottom: 2px solid #e4e7ed;
			}
		}
	}

	.no-selection {
		display: flex;
		align-items: center;
		justify-content: center;
		height: 200px;
		color: #909399;
	}
}
</style>