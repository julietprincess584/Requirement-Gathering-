# WELO APP - REQUIREMENT GATHERING
By: Juliet Dimongso
Role: Requirement Gathering

## Findings
1. Students don't know which courses they failed until late
2. Students register for wrong courses, even courses they passed
3. Resit registration is manual and slow
4. Students miss the deadline because there is no reminder
5. Admin cannot easily see who registered
6. After payment, students get no receipt

## Problem
Students struggle to register for resit. They register wrong courses and miss deadlines.

## Objectives
1. Show results to student
2. System auto-detects failed courses
3. Student registers only failed courses
4. Auto calculate fees
5. Pay with MoMo
6. Admin approves

## Functional Requirements
FR1: Login with Student ID + Password
FR2: View Results - Failed = Score below 40 or Grade F/E. System auto-detects.
FR3: Resit Registration - Only failed courses show. Block duplicate and late registration.
FR4: Fee = GHc 100 per course. Total = courses x 100
FR5: Payment via MoMo / Card
FR6: Receipt / History with Pending / Approved status
FR7: Admin can approve, set deadline, view reports

## Non-Functional
Simple to use, Secure, Fast, Works on phone

## User Stories
As a student, I want to see my failed courses automatically so I don't register wrong course.
As an admin, I want to approve resits.