---
layout: page
title: Fools Community Schedule
---

{% for week in site.data.schedule %}
<div class="mb-12">
    <div class="flex items-center gap-3 mb-6">
        <span class="bg-indigo-600 text-white px-3 py-1 rounded-full text-sm font-bold">WEEK {{ week.week_number }}</span>
        <h2 class="text-2xl font-bold text-slate-800">{{ week.range }}</h2>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        {% for day in week.days %}
        <div class="glass-card p-4 rounded-2xl shadow-sm border-l-4 border-{{ day.items[0].color }}-400">
            <div class="flex justify-between items-start mb-2">
                <h3 class="font-bold text-lg">{{ day.day }} <span class="text-slate-400 font-normal text-sm">{{ day.date }}</span></h3>
                {% if day.people %}<span class="text-xs text-slate-400">{{ day.people }} People</span>{% endif %}
            </div>
            <div class="space-y-2">
                {% for item in day.items %}
                <div class="flex items-start gap-2">
                    <span class="bg-{{ item.color }}-100 text-{{ item.color }}-700 text-[10px] font-bold px-2 py-0.5 rounded">{{ item.type }}</span>
                    <p class="text-sm"><span class="font-semibold text-indigo-600">{{ item.title }}</span> <span class="text-slate-400 text-xs">({{ item.time }})</span></p>
                </div>
                {% endfor %}
            </div>
        </div>
        {% endfor %}
    </div>

    {% if week.spacecare %}
    <div class="mt-6 bg-white p-4 rounded-xl border border-slate-200">
        <h4 class="text-xs font-bold text-slate-400 uppercase mb-2">Spacecare Assignments</h4>
        <p class="text-sm text-slate-700">{{ week.spacecare }}</p>
    </div>
    {% endif %}
</div>
{% endfor %}
