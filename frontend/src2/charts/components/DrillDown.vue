<script setup lang="ts">
import { debounce } from 'frappe-ui'
import { Combine } from 'lucide-vue-next'
import { inject, provide, ref, nextTick, onMounted } from 'vue'
import { wheneverChanges } from '../../helpers'
import QueryBuilderToolbar from '../../query/components/QueryBuilderToolbar.vue'
import QueryDataTable from '../../query/components/QueryDataTable.vue'
import QueryOperations from '../../query/components/QueryOperations.vue'
import { count, makeDimension } from '../../query/helpers'
import { Query } from '../../query/query'
import { QueryResultColumn } from '../../types/query.types'
import { Dashboard } from '../../dashboard/dashboard'

const props = defineProps<{ query: Query }>()

const dashboard = inject<Dashboard>('dashboard')!
const chartName = inject<string>('chartName', '')
if (dashboard && chartName) {
	const adhocFilters = dashboard.getAdhocFilters(chartName)
	if (adhocFilters) {
		props.query.adhocFilters = adhocFilters
	}
}

const show = defineModel<boolean>()
const isQueryReady = ref(false)
const isInIframe = ref(false)

onMounted(() => {
	// Detect if component is rendered inside an iframe
	isInIframe.value = window.self !== window.top
	
	// If in iframe, ensure modal container exists and is properly styled
	if (isInIframe.value) {
		// Ensure #modals container exists
		let modalsContainer = document.getElementById('modals')
		if (!modalsContainer) {
			modalsContainer = document.createElement('div')
			modalsContainer.id = 'modals'
			document.body.appendChild(modalsContainer)
		}
		
		// Add iframe-specific styles to ensure modals are visible
		const style = document.createElement('style')
		style.id = 'iframe-modal-fix'
		style.textContent = `
			/* Ensure Dialog overlay covers entire iframe viewport */
			/* Target common dialog/modal overlay patterns */
			body > [role="dialog"],
			body > [data-dialog-overlay],
			body > .dialog-overlay,
			body > .modal-overlay,
			#modals [role="dialog"],
			#modals [data-dialog-overlay],
			#modals .dialog-overlay,
			#modals .modal-overlay {
				position: fixed !important;
				top: 0 !important;
				left: 0 !important;
				width: 100vw !important;
				height: 100vh !important;
				z-index: 999998 !important;
			}
			
			/* Ensure Dialog content is visible */
			body > [role="dialog"] > *,
			body > [data-dialog-content],
			body > .dialog-content,
			body > .modal-content,
			#modals [role="dialog"] > *,
			#modals [data-dialog-content],
			#modals .dialog-content,
			#modals .modal-content {
				position: relative !important;
				z-index: 999999 !important;
			}
			
			/* Prevent overflow clipping on containers */
			html, body {
				overflow: visible !important;
			}
			
			/* Ensure modals container doesn't clip */
			#modals {
				position: relative !important;
				z-index: 999999 !important;
			}
		`
		document.head.appendChild(style)
	}
})

wheneverChanges(
	show,
	() => {
		if (show.value) {
			isQueryReady.value = false
			nextTick(async () => {
				await props.query.execute(true)
				isQueryReady.value = true
			})
		}
	},
	{ immediate: true },
)

provide('query', props.query)

function _groupBy(column: QueryResultColumn) {
	props.query.addSummarize({
		dimensions: [makeDimension(column)],
		measures: [count()],
	})
}
// FIX: debug why groupBy is called twice
const groupBy = debounce(_groupBy, 50)
</script>

<template>
	<Dialog
		v-model="show"
		:options="{
			title: 'Drill Down',
			size: '5xl',
		}"
	>
		<template #body-content>
			<div v-if="!isQueryReady" class="flex h-[32rem] w-full items-center justify-center">
				<LoadingIndicator class="h-5 w-5 text-gray-600" />
			</div>
			<div v-else class="relative flex h-[32rem] w-full flex-1 gap-4 overflow-hidden bg-white">
				<div class="flex h-full flex-1 flex-col gap-2 overflow-hidden p-0.5">
					<QueryBuilderToolbar></QueryBuilderToolbar>
					<div class="flex flex-1 overflow-hidden rounded border">
						<QueryDataTable
							:enable-sort="true"
							:enable-drill-down="true"
							:query="props.query"
						>
							<template #header-prefix="{ column }">
								<Tooltip text="Group By" :hover-delay="0.2">
									<Button
										variant="ghost"
										class="rounded-none"
										@click="() => groupBy(column)"
									>
										<template #icon>
											<Combine
												class="h-4 w-4 text-gray-700"
												stroke-width="1.5"
											/>
										</template>
									</Button>
								</Tooltip>
							</template>
						</QueryDataTable>
					</div>
				</div>
				<div
					class="relative z-[1] flex h-full w-[17rem] flex-shrink-0 overflow-y-auto rounded border bg-white"
				>
					<QueryOperations />
				</div>
			</div>
		</template>
	</Dialog>
</template>
